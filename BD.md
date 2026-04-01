# Documentação do Banco de Dados — StockFlow

## Visão Geral
Sistema SaaS multi-tenant com 71 tabelas, RLS em todas, 211 policies, isolamento por `company_id`.

**Última Atualização:** 12/02/2026

### Características
- ✅ Multi-tenancy (isolamento via `get_my_company_id()`)
- ✅ RLS em todas as tabelas (211 policies)
- ✅ Autenticação via Supabase Auth
- ✅ Roles em tabela separada (`user_roles`)
- ✅ Edge Functions para operações administrativas
- ✅ Auditoria completa (admin_logs, security_logs, impersonation_logs)
- ✅ Sistema de limites por empresa (company_limits)
- ✅ Modo Ajuda (Impersonação) auditado

### Enums
- `app_role`: platform_admin, super_admin, unit_admin, technician, requestor, totem, autoatendimento
- `module_type`: estoque, vendas, financeiro, clientes, abastecimento, contratos, rh_administrativo, agendamentos_reservas, regras_inteligentes, indicacao, autoatendimento
- `compliance_status`: conforme, nao_conforme, vencido, pendente
- `employee_status`: ativo, inativo, afastado, ferias, desligado
- `employment_type`: clt, pj, estagiario, temporario, terceirizado

---

## Tabelas

### 1. companies
Empresas cadastradas na plataforma.

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | gen_random_uuid() | PK |
| name | text | NOT NULL | — | Nome da empresa |
| trade_name | text | NULL | — | Nome fantasia |
| document | text | NULL | — | CNPJ |
| address | text | NULL | — | Endereço |
| phone | text | NULL | — | Telefone |
| email | text | NULL | — | Email |
| blocked | boolean | NULL | false | Empresa bloqueada |
| created_at | timestamptz | NULL | now() | — |
| updated_at | timestamptz | NULL | now() | — |

**RLS:** Super admins veem sua empresa; Platform admins veem todas; Anon bloqueado.

---

### 2. profiles
Perfis dos usuários (1:1 com auth.users).

| Coluna | Tipo | Nullable | Default | Descrição |
|--------|------|----------|---------|-----------|
| id | uuid | NOT NULL | — | PK (= auth.users.id) |
| company_id | uuid | NULL | — | FK → companies |
| full_name | text | NOT NULL | — | Nome completo |
| email | text | NOT NULL | — | Email |
| username | text | NOT NULL | — | Username |
| phone | text | NULL | — | Telefone |
| sector | text | NULL | — | Setor |
| base_profile | text | NULL | — | Perfil base |
| blocked | boolean | NULL | false | Bloqueado |
| must_change_password | boolean | NULL | false | Forçar troca de senha |
| password_last_changed_at | timestamptz | NULL | now() | — |
| last_password_change | timestamptz | NULL | — | — |
| password_reset_at | timestamptz | NULL | — | — |
| impersonating_company_id | uuid | NULL | — | Modo Ajuda ativo |
| created_at | timestamptz | NULL | now() | — |
| updated_at | timestamptz | NULL | now() | — |

**RLS:** Usuários veem próprio perfil; Admins veem perfis da empresa; Platform admins veem todos.

---

### 3. user_roles
Roles dos usuários (tabela separada para evitar escalada de privilégios).

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| user_id | uuid | NOT NULL | — | FK → auth.users |
| role | app_role | NOT NULL | — |

**RLS:** Usuários veem próprios; Super admins gerenciam unit_admin/technician; Platform admins gerenciam todos.

---

### 4. units
Unidades/filiais de cada empresa.

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — | FK → companies |
| name | text | NOT NULL | — |
| address | text | NULL | — |
| phone | text | NULL | — |
| responsible | text | NULL | — |
| created_at | timestamptz | NULL | now() |
| updated_at | timestamptz | NULL | now() |

---

### 5. user_units
Relação usuário ↔ unidades.

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| user_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| is_primary | boolean | NOT NULL | false |
| created_at | timestamptz | NULL | now() |

---

### 6. company_modules
Módulos habilitados por empresa.

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| module_name | module_type | NOT NULL | — |
| is_enabled | boolean | NOT NULL | false |
| enabled_at | timestamptz | NULL | — |
| enabled_by | uuid | NULL | — |
| disabled_at | timestamptz | NULL | — |
| disabled_by | uuid | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 7. user_modules
Acesso individual do usuário a módulos.

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| user_id | uuid | NOT NULL | — |
| module_name | module_type | NOT NULL | — |
| is_enabled | boolean | NOT NULL | true |
| enabled_at | timestamptz | NULL | now() |
| enabled_by | uuid | NULL | — |
| disabled_at | timestamptz | NULL | — |
| disabled_by | uuid | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 8. company_limits
Limites de plano por empresa (1:1).

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| max_users | integer | NULL | — |
| max_products | integer | NULL | — |
| max_sales_per_month | integer | NULL | — |
| max_whatsapp_messages_per_month | integer | NULL | — |
| max_self_service_sessions | integer | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

**Nota:** NULL = ilimitado.

---

### 9. company_settings
Configurações por empresa (key-value).

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| setting_key | text | NOT NULL | — |
| setting_value | jsonb | NOT NULL | '{}' |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 10. stock_items
Itens de estoque.

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| code | text | NOT NULL | — |
| category | text | NULL | — |
| unit | text | NOT NULL | — |
| current_quantity | numeric | NOT NULL | 0 |
| minimum_quantity | numeric | NOT NULL | 0 |
| reserved_quantity | numeric | NOT NULL | 0 |
| unit_value | numeric | NOT NULL | 0 |
| hidden | boolean | NOT NULL | false |
| hide_from_charts | boolean | NOT NULL | false |
| is_for_sale | boolean | NOT NULL | false |
| sale_price | numeric | NULL | 0 |
| profit_margin_value | numeric | NULL | 0 |
| profit_margin_type | text | NULL | 'percentage' |
| has_expiry | boolean | NOT NULL | false |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

**Constraint:** UNIQUE (company_id, unit_id, code)
**Trigger:** check_stock_alert — notifica quando estoque < mínimo (exceto hidden)

---

### 11. stock_movements
Movimentações de estoque (IMUTÁVEL — UPDATE/DELETE bloqueados).

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| stock_item_id | uuid | NOT NULL | — |
| type | text | NOT NULL | — |
| quantity | numeric | NOT NULL | — |
| unit_value | numeric | NOT NULL | — |
| total_value | numeric | NOT NULL | — |
| sector | text | NULL | — |
| cost_center | text | NULL | — |
| responsible_person | text | NOT NULL | — |
| reason | text | NOT NULL | — |
| contract_id | uuid | NULL | — |
| contract_number | text | NULL | — |
| created_at | timestamptz | NOT NULL | now() |

---

### 12. stock_requests
Solicitações de estoque.

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| requestor_id | uuid | NULL | — |
| sector | text | NOT NULL | — |
| status | text | NOT NULL | 'pending' |
| observations | text | NULL | — |
| approved_by | uuid | NULL | — |
| approved_at | timestamptz | NULL | — |
| delivered_by | uuid | NULL | — |
| delivered_at | timestamptz | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 13. stock_request_items

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| request_id | uuid | NOT NULL | FK → stock_requests |
| stock_item_id | uuid | NOT NULL | FK → stock_items |
| quantity | numeric | NOT NULL | — |
| created_at | timestamptz | NOT NULL | now() |

---

### 14. stock_item_batches
Lotes de itens com validade.

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| stock_item_id | uuid | NOT NULL | — |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| batch_number | text | NULL | — |
| quantity | numeric | NOT NULL | 0 |
| unit_price | numeric | NOT NULL | 0 |
| expiry_date | date | NOT NULL | — |
| movement_id | uuid | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 15. stock_item_barcodes

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| stock_item_id | uuid | NOT NULL | — |
| barcode | text | NOT NULL | — |
| is_primary | boolean | NOT NULL | false |
| created_at | timestamptz | NOT NULL | now() |

---

### 16. stock_item_suppliers

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| stock_item_id | uuid | NOT NULL | — |
| supplier_id | uuid | NOT NULL | — |
| company_id | uuid | NOT NULL | — |
| unit_price | numeric | NOT NULL | 0 |
| delivery_days | integer | NULL | 0 |
| is_preferred | boolean | NOT NULL | false |
| notes | text | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 17. stock_price_history

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| stock_item_id | uuid | NOT NULL | — |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| supplier_id | uuid | NULL | — |
| movement_id | uuid | NULL | — |
| quantity | numeric | NOT NULL | — |
| unit_price | numeric | NOT NULL | — |
| total_value | numeric | NOT NULL | — |
| invoice_number | text | NULL | — |
| notes | text | NULL | — |
| created_at | timestamptz | NOT NULL | now() |

---

### 18. purchase_suggestions_history

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| stock_item_id | uuid | NOT NULL | — |
| quantity_at_suggestion | numeric | NOT NULL | — |
| avg_daily_consumption | numeric | NOT NULL | — |
| days_remaining | integer | NOT NULL | — |
| suggested_quantity | numeric | NOT NULL | — |
| purchase_quantity | numeric | NULL | — |
| purchase_unit_price | numeric | NULL | — |
| purchase_total_value | numeric | NULL | — |
| status | text | NOT NULL | 'pending' |
| invoice_number | text | NULL | — |
| action_date | timestamptz | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 19. equipment

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| category_id | uuid | NULL | FK → equipment_categories |
| responsible_person_id | uuid | NULL | FK → profiles |
| name | text | NOT NULL | — |
| model | text | NULL | — |
| serial_number | text | NULL | — |
| description | text | NULL | — |
| status | text | NULL | 'available' |
| location | text | NULL | — |
| image_url | text | NULL | — |
| created_at | timestamptz | NULL | now() |
| updated_at | timestamptz | NULL | now() |

---

### 20. equipment_categories

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| description | text | NULL | — |
| created_at | timestamptz | NULL | now() |
| updated_at | timestamptz | NULL | now() |

---

### 21. equipment_movements (IMUTÁVEL)

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| equipment_id | uuid | NOT NULL | — |
| moved_by | uuid | NOT NULL | — |
| responsible_person_id | uuid | NULL | — |
| responsible_person_name | text | NULL | — |
| previous_status | text | NULL | — |
| new_status | text | NOT NULL | — |
| destination | text | NOT NULL | — |
| ticket_reason | text | NOT NULL | — |
| observations | text | NULL | — |
| created_at | timestamptz | NULL | now() |

---

### 22. suppliers

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| cnpj | text | NULL | — |
| phone | text | NULL | — |
| email | text | NULL | — |
| address | text | NULL | — |
| contact_person | text | NULL | — |
| notes | text | NULL | — |
| status | text | NULL | 'active' |
| rating | integer | NULL | 3 |
| delivery_days_min | integer | NULL | 0 |
| delivery_days_max | integer | NULL | 0 |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 23. sales

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| customer_id | uuid | NULL | — |
| seller_id | uuid | NULL | — |
| sale_number | integer | NOT NULL | nextval sequence |
| status | text | NOT NULL | 'draft' |
| subtotal | numeric | NOT NULL | 0 |
| discount_amount | numeric | NULL | 0 |
| discount_percentage | numeric | NULL | 0 |
| total_amount | numeric | NOT NULL | 0 |
| paid_amount | numeric | NULL | 0 |
| change_amount | numeric | NULL | 0 |
| payment_method | text | NULL | — |
| payment_methods | jsonb | NULL | '[]' |
| payment_status | text | NULL | 'pending' |
| installments | integer | NULL | 1 |
| notes | text | NULL | — |
| coupon_code | text | NULL | — |
| referral_coupon_id | uuid | NULL | — |
| completed_at | timestamptz | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 24. sale_items

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| sale_id | uuid | NOT NULL | FK → sales |
| stock_item_id | uuid | NOT NULL | FK → stock_items |
| quantity | numeric | NOT NULL | — |
| unit_price | numeric | NOT NULL | — |
| discount_amount | numeric | NULL | 0 |
| total_price | numeric | NOT NULL | — |
| created_at | timestamptz | NOT NULL | now() |

---

### 25. customers

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| document | text | NULL | — |
| email | text | NULL | — |
| phone | text | NULL | — |
| address | text | NULL | — |
| city | text | NULL | — |
| state | text | NULL | — |
| zip_code | text | NULL | — |
| notes | text | NULL | — |
| credit_limit | numeric | NULL | 0 |
| current_balance | numeric | NULL | 0 |
| is_active | boolean | NOT NULL | true |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 26. financial_accounts

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NULL | — |
| name | text | NOT NULL | — |
| type | text | NOT NULL | — |
| initial_balance | numeric | NOT NULL | 0 |
| current_balance | numeric | NOT NULL | 0 |
| is_active | boolean | NOT NULL | true |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 27. financial_categories

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| type | text | NOT NULL | — |
| color | text | NULL | — |
| icon | text | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 28. financial_transactions

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NULL | — |
| account_id | uuid | NULL | FK → financial_accounts |
| category_id | uuid | NULL | FK → financial_categories |
| contract_id | uuid | NULL | FK → contracts |
| type | text | NOT NULL | — |
| description | text | NOT NULL | — |
| amount | numeric | NOT NULL | — |
| status | text | NOT NULL | 'pending' |
| due_date | date | NOT NULL | — |
| payment_date | date | NULL | — |
| payment_method | text | NULL | — |
| payment_time | time | NULL | — |
| paid_amount | numeric | NULL | — |
| paid_by | uuid | NULL | — |
| expense_type | text | NULL | — |
| notes | text | NULL | — |
| reference_id | uuid | NULL | — |
| reference_type | text | NULL | — |
| is_recurring | boolean | NULL | false |
| recurrence_interval | text | NULL | — |
| recurrence_end_date | date | NULL | — |
| parent_transaction_id | uuid | NULL | — |
| is_locked | boolean | NULL | false |
| created_by | uuid | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 29. contracts

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| contract_number | text | NULL | — |
| contract_type | text | NOT NULL | 'saldo' |
| status | text | NOT NULL | 'active' |
| supplier_id | uuid | NULL | — |
| supplier_name | text | NULL | — |
| customer_id | uuid | NULL | — |
| total_value | numeric | NOT NULL | 0 |
| used_value | numeric | NOT NULL | 0 |
| available_balance | numeric | NULL | — |
| total_quantity | numeric | NULL | 0 |
| used_quantity | numeric | NULL | 0 |
| start_date | date | NOT NULL | — |
| end_date | date | NOT NULL | — |
| integrate_finance | boolean | NOT NULL | false |
| finance_account_id | uuid | NULL | — |
| finance_category_id | uuid | NULL | — |
| finance_cost_center | text | NULL | — |
| default_payment_method | text | NULL | — |
| recurrence_interval | text | NULL | — |
| recurrence_value | numeric | NULL | 0 |
| notes | text | NULL | — |
| created_by | uuid | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

**Trigger:** update_contract_used_value — atualiza used_value via financial_transactions

---

### 30. contract_items

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| contract_id | uuid | NOT NULL | FK → contracts |
| stock_item_id | uuid | NOT NULL | FK → stock_items |
| quantity | numeric | NULL | 0 |
| unit_value | numeric | NULL | 0 |
| notes | text | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 31. contract_usage_history

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| contract_id | uuid | NOT NULL | — |
| transaction_id | uuid | NULL | — |
| stock_movement_id | uuid | NULL | — |
| stock_item_id | uuid | NULL | — |
| amount | numeric | NOT NULL | — |
| quantity_consumed | numeric | NULL | 0 |
| description | text | NULL | — |
| used_by | uuid | NULL | — |
| used_at | timestamptz | NOT NULL | now() |

---

### 32. fuel_supplies

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| stock_item_id | uuid | NOT NULL | — |
| stock_movement_id | uuid | NULL | — |
| tank_id | uuid | NULL | — |
| category | text | NOT NULL | — |
| supply_date | timestamptz | NOT NULL | — |
| consumption_date | timestamptz | NOT NULL | — |
| quantity_out | numeric | NOT NULL | — |
| previous_balance | numeric | NOT NULL | — |
| current_balance | numeric | NOT NULL | — |
| physical_balance | numeric | NULL | — |
| balance_difference | numeric | NULL | — |
| difference_percentage | numeric | NULL | — |
| has_divergence | boolean | NULL | false |
| current_km / previous_km | numeric | NULL | — |
| current_hourmeter / previous_hourmeter | numeric | NULL | — |
| km_difference / hourmeter_difference | numeric | NULL | — |
| consumption_per_km / consumption_per_hour | numeric | NULL | — |
| cost_center | text | NULL | — |
| migo | text | NULL | — |
| observations | text | NULL | — |
| created_by | uuid | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 33. fuel_tanks

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 34. booking_resources

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| resource_type | text | NOT NULL | — |
| description | text | NULL | — |
| capacity | integer | NULL | — |
| is_active | boolean | NULL | true |
| allows_recurrence | boolean | NULL | true |
| min_advance_hours | integer | NULL | 1 |
| max_duration_hours | integer | NULL | 8 |
| available_from | time | NULL | '08:00' |
| available_until | time | NULL | '18:00' |
| available_days | integer[] | NULL | '{1,2,3,4,5}' |
| available_equipment | text[] | NULL | — |
| plate_number | text | NULL | — |
| fuel_type | text | NULL | — |
| usage_rules | text | NULL | — |
| created_by | uuid | NULL | — |
| created_at | timestamptz | NULL | now() |
| updated_at | timestamptz | NULL | now() |

---

### 35. bookings

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| resource_id | uuid | NOT NULL | FK → booking_resources |
| title | text | NOT NULL | — |
| description | text | NULL | — |
| start_time | timestamptz | NOT NULL | — |
| end_time | timestamptz | NOT NULL | — |
| status | text | NOT NULL | 'confirmed' |
| booked_by | uuid | NOT NULL | FK → profiles |
| cancelled_by | uuid | NULL | — |
| cancelled_at | timestamptz | NULL | — |
| cancellation_reason | text | NULL | — |
| participants | text[] | NULL | — |
| is_recurring | boolean | NULL | false |
| recurrence_rule | text | NULL | — |
| recurrence_end_date | date | NULL | — |
| parent_booking_id | uuid | NULL | FK → bookings |
| created_at | timestamptz | NULL | now() |
| updated_at | timestamptz | NULL | now() |

---

### 36. booking_history

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| booking_id | uuid | NOT NULL | FK → bookings |
| changed_by | uuid | NULL | — |
| action | text | NOT NULL | — |
| old_values | jsonb | NULL | — |
| new_values | jsonb | NULL | — |
| created_at | timestamptz | NULL | now() |

---

### 37. employees

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| unit_id | uuid | NOT NULL | — |
| full_name | text | NOT NULL | — |
| cpf | text | NOT NULL | — |
| email | text | NULL | — |
| phone | text | NULL | — |
| position | text | NOT NULL | — |
| department | text | NOT NULL | — |
| cost_center | text | NULL | — |
| employment_type | employment_type | NOT NULL | 'clt' |
| status | employee_status | NOT NULL | 'ativo' |
| admission_date | date | NOT NULL | — |
| termination_date | date | NULL | — |
| manager_id | uuid | NULL | FK → employees |
| profile_id | uuid | NULL | FK → profiles |
| notes | text | NULL | — |
| created_by | uuid | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

**Trigger:** log_employee_changes — registra alterações em employee_history

---

### 38. employee_history

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| employee_id | uuid | NOT NULL | FK → employees |
| changed_by | uuid | NULL | — |
| change_type | text | NOT NULL | — |
| old_values | jsonb | NULL | — |
| new_values | jsonb | NULL | — |
| created_at | timestamptz | NOT NULL | now() |

---

### 39. employee_nr_compliance

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| employee_id | uuid | NOT NULL | — |
| nr_id | uuid | NOT NULL | FK → regulatory_standards |
| training_date | date | NOT NULL | — |
| expiry_date | date | NOT NULL | — |
| status | compliance_status | NOT NULL | 'conforme' |
| certificate_number | text | NULL | — |
| responsible_technician | text | NULL | — |
| document_id | uuid | NULL | — |
| notes | text | NULL | — |
| created_by | uuid | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 40. regulatory_standards

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| code | text | NOT NULL | — |
| name | text | NOT NULL | — |
| description | text | NULL | — |
| validity_months | integer | NOT NULL | 12 |
| is_active | boolean | NOT NULL | true |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 41. nr_requirements

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| nr_id | uuid | NOT NULL | FK → regulatory_standards |
| applies_to_position | text | NULL | — |
| applies_to_department | text | NULL | — |
| is_mandatory | boolean | NOT NULL | true |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 42. hr_documents

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| employee_id | uuid | NOT NULL | — |
| document_type | text | NOT NULL | — |
| title | text | NOT NULL | — |
| description | text | NULL | — |
| file_url | text | NULL | — |
| file_name | text | NULL | — |
| issue_date | date | NULL | — |
| expiry_date | date | NULL | — |
| version | integer | NOT NULL | 1 |
| is_current | boolean | NOT NULL | true |
| created_by | uuid | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 43. hr_document_views

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| document_id | uuid | NOT NULL | FK → hr_documents |
| viewed_by | uuid | NOT NULL | — |
| viewed_at | timestamptz | NOT NULL | now() |

---

### 44. medical_leaves

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| employee_id | uuid | NOT NULL | — |
| leave_type | text | NOT NULL | — |
| start_date | date | NOT NULL | — |
| end_date | date | NOT NULL | — |
| total_days | integer | NULL | — |
| cid_code | text | NULL | — |
| notes | text | NULL | — |
| document_id | uuid | NULL | — |
| created_by | uuid | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 45. time_entries

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| employee_id | uuid | NOT NULL | — |
| entry_date | date | NOT NULL | — |
| entry_time | time | NOT NULL | — |
| entry_type | text | NOT NULL | — |
| is_manual_adjustment | boolean | NOT NULL | false |
| adjusted_by | uuid | NULL | — |
| justification | text | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 46. hr_settings

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| setting_key | text | NOT NULL | — |
| setting_value | jsonb | NOT NULL | '{}' |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 47. intelligent_rules

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| name | text | NOT NULL | — |
| description | text | NULL | — |
| target_module | text | NOT NULL | — |
| event_type | text | NOT NULL | — |
| conditions | jsonb | NOT NULL | '[]' |
| actions | jsonb | NOT NULL | '[]' |
| is_active | boolean | NOT NULL | true |
| priority | integer | NOT NULL | 0 |
| created_by | uuid | NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 48. intelligent_rule_logs

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| rule_id | uuid | NOT NULL | — |
| rule_name | text | NOT NULL | — |
| target_module | text | NOT NULL | — |
| event_type | text | NOT NULL | — |
| affected_record_id | text | NULL | — |
| affected_user_id | uuid | NULL | — |
| action_taken | jsonb | NOT NULL | — |
| result | text | NOT NULL | — |
| error_message | text | NULL | — |
| executed_at | timestamptz | NOT NULL | now() |

---

### 49. referral_settings

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| is_active | boolean | NOT NULL | false |
| referred_discount_type | text | NOT NULL | 'percentage' |
| referred_discount_value | numeric | NOT NULL | 10 |
| referrer_reward_type | text | NOT NULL | 'discount' |
| referrer_reward_value | numeric | NOT NULL | 5 |
| referrer_reward_is_percentage | boolean | NOT NULL | true |
| max_referrals_per_customer | integer | NULL | — |
| max_reward_accumulation | numeric | NULL | — |
| coupon_expiry_days | integer | NULL | 30 |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 50. referral_coupons

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| referrer_customer_id | uuid | NOT NULL | — |
| coupon_code | text | NOT NULL | — |
| is_active | boolean | NOT NULL | true |
| times_used | integer | NOT NULL | 0 |
| max_uses | integer | NULL | — |
| expires_at | timestamptz | NULL | — |
| created_at | timestamptz | NOT NULL | now() |

---

### 51. referral_usages

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| coupon_id | uuid | NOT NULL | — |
| referred_customer_id | uuid | NOT NULL | — |
| sale_id | uuid | NULL | — |
| discount_applied | numeric | NOT NULL | 0 |
| referrer_reward_earned | numeric | NOT NULL | 0 |
| used_at | timestamptz | NOT NULL | now() |

---

### 52. referral_rewards

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| customer_id | uuid | NOT NULL | — |
| total_earned | numeric | NOT NULL | 0 |
| total_used | numeric | NOT NULL | 0 |
| current_balance | numeric | NOT NULL | 0 |
| updated_at | timestamptz | NOT NULL | now() |

---

### 53. notifications

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| user_id | uuid | NULL | — |
| title | text | NOT NULL | — |
| message | text | NOT NULL | — |
| type | text | NOT NULL | — |
| link | text | NULL | — |
| read | boolean | NOT NULL | false |
| created_at | timestamptz | NOT NULL | now() |

**RLS:** DELETE bloqueado (preserva histórico). Anon bloqueado.

---

### 54. autocomplete_options

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| type | text | NOT NULL | — |
| value | text | NOT NULL | — |
| created_at | timestamptz | NOT NULL | now() |
| updated_at | timestamptz | NOT NULL | now() |

---

### 55-58. Tabelas de Segurança e Auditoria

**admin_logs**: Ações administrativas (imutável)
**security_logs**: Eventos de segurança (login, lockout, etc.)
**impersonation_logs**: Histórico de Modo Ajuda
**login_attempts**: Tentativas de login com lockout

---

### 59-60. Sessões

**active_sessions**: Sessões de usuários autenticados
**self_service_sessions**: Sessões de autoatendimento

---

### 61. self_service_tokens

| Coluna | Tipo | Nullable | Default |
|--------|------|----------|---------|
| id | uuid | NOT NULL | gen_random_uuid() |
| company_id | uuid | NOT NULL | — |
| token | text | NOT NULL | — |
| is_active | boolean | NOT NULL | true |
| expires_at | timestamptz | NOT NULL | — |
| created_at | timestamptz | NOT NULL | now() |

---

### 62-64. Configurações Globais

**platform_settings**: Configurações da plataforma (key-value)
**platform_security_settings**: Políticas de segurança (login, senha, sessão)
**platform_modules**: Catálogo de módulos disponíveis
**security_settings**: Configurações legadas de segurança

---

### 65-67. Permissões e Acesso

**user_action_permissions**: Permissões granulares por ação
**role_permissions**: Permissões por role (can_view, can_edit, can_delete)
**profile_dashboard_access**: Acesso ao dashboard por role

---

### 68. user_shortcuts / 69. admin_shortcut_settings
Atalhos personalizados por usuário e configurações de atalhos da empresa.

---

### 70. password_reset_tokens
Tokens de reset de senha com expiração.

---

## Funções SQL Principais

| Função | Tipo | Descrição |
|--------|------|-----------|
| get_my_company_id() | SECURITY DEFINER | Retorna company_id efetivo (suporta impersonação) |
| has_role(user_id, role) | SECURITY DEFINER | Verifica role sem recursão |
| is_user_blocked(user_id) | SECURITY DEFINER | Verifica bloqueio |
| start_impersonation(_company_id) | SECURITY DEFINER | Inicia Modo Ajuda |
| stop_impersonation() | SECURITY DEFINER | Encerra Modo Ajuda |
| record_login_attempt() | SECURITY DEFINER | Registra tentativa de login |
| check_login_lockout(email) | SECURITY DEFINER | Verifica bloqueio de login |
| clear_user_lockout(email) | SECURITY DEFINER | Desbloqueia usuário |
| invalidate_user_sessions(user_id) | SECURITY DEFINER | Encerra sessões |
| check_company_limit(company_id, type) | SECURITY DEFINER | Valida limites |
| generate_self_service_token(company_id) | SECURITY DEFINER | Gera token autoatendimento |
| validate_self_service_token(token) | SECURITY DEFINER | Valida token |
| handle_new_user() | TRIGGER | Cria profile/empresa no signup |
| check_stock_alert() | TRIGGER | Notifica estoque baixo |
| log_employee_changes() | TRIGGER | Audita alterações em employees |
| update_contract_used_value() | TRIGGER | Atualiza saldo do contrato |
| expire_old_requests() | FUNCTION | Expira solicitações antigas |
| delete_company_cascade(company_id) | SECURITY DEFINER | Exclusão cascata |
| log_admin_action() | SECURITY DEFINER | Registra ação administrativa |
| can_access_module(module_name) | SECURITY DEFINER | Verifica acesso a módulo |
| is_module_enabled(company_id, module) | SECURITY DEFINER | Verifica módulo ativo |
| user_has_module_access(user_id, module) | SECURITY DEFINER | Verifica acesso do usuário |

---

## Edge Functions

| Função | Método | Descrição |
|--------|--------|-----------|
| create-team-member | POST | Cria usuário (valida limites) |
| reset-user-password | POST | Reseta senha (Platform Admin) |
| delete-user | POST | Remove usuário |
| self-service-request | POST | Solicitação autoatendimento |
| self-service-stock | POST | Consulta estoque autoatendimento |

---

**Desenvolvido por @Davi_Rangel_nc**
**Última atualização: 12/02/2026**
