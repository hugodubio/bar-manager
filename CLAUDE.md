# BAR MANAGER — Projecto Claude Code

## Contexto do Projecto
App de gestão de bar para uma associação cultural. Substitui vários ficheiros Excel que eram preenchidos manualmente e copiados entre si. Usado em tablet no bar durante eventos.

## Stack
- **Single HTML file** com CSS e JavaScript inline
- **localStorage** para persistência de dados (sem backend)
- **Fonts:** Space Mono (valores numéricos) + Barlow Condensed (UI) via Google Fonts
- **Idioma:** Português. Datas: DD/MM/AAAA. Moeda: € com 2 decimais, separador vírgula

---

## Utilizadores & Autenticação

Dois roles com login por username + password (guardado em localStorage):

| Role | Username padrão | Password padrão | Acesso |
|------|----------------|-----------------|--------|
| Admin | admin | admin1234 | Tudo |
| Staff | staff | staff1234 | Stock (só atualizar quantidades) + Eventos (só Bar Summary + stock de turno) |

- Header mostra utilizador atual + role + botão Logout
- Tabs do nav só mostram o que o role pode aceder
- Passwords alteráveis nas Definições (Admin only)

---

## Design System

```css
--bg: #0a0a0f
--surface: #13131a
--surface2: #1c1c26
--border: #2a2a38
--accent: #e8ff47        /* amarelo-verde, cor principal */
--accent2: #ff6b35       /* laranja */
--accent3: #47d4ff       /* azul */
--text: #e8e8f0
--text-muted: #7a7a94
--green: #4ade80
--red: #f87171
--yellow: #fbbf24
```

- Tema escuro, tablet-first
- Touch targets mínimo 44px
- Inputs grandes e legíveis
- Badges de estado: BAIXO (red), ATENÇÃO (yellow), OK (green)
- Toast notifications para confirmações

---

## Páginas

### 1. Dashboard (Admin only)
Stat cards no topo:
- Caixa Total (soma de todas as caixas)
- Eventos este mês (count)
- Total Memberships € (soma do mês)

Secções:
- **Resumo de Caixa:** breakdown das 6 caixas com valores actuais
- **Alertas de Stock:** produtos abaixo do mínimo com badge BAIXO
- **Pagamentos a Promoters:** eventos com TO PAY > 0 e status "A Pagar"
- **Últimos 5 eventos:** data, nome, total revenue, nº entradas
- **Resumo de evento:** card automático quando um evento é guardado

---

### 2. Eventos
Lista de eventos com botão para abrir detalhe.

**Admin:** acesso total  
**Staff:** só preenche Bar Summary + contagem de stock de fim de turno

#### Criar Evento (Admin)
Campos: Nome, Data, Venue Fee €, Promoter

#### Detalhe do Evento

**BAR SUMMARY:**
| Campo | Notas |
|-------|-------|
| Float Inicial Bar | default €50 |
| Contagem Final Caixa Bar | inserir manualmente |
| Pagamentos MB Bar | multibanco |
| Copos € | receita copos |
| Drinks Artistas € | custo |
| Petty Cash Bar € | pequenas despesas |

Cálculos automáticos:
- `Bar Revenue = (End Cash - Float) + MB + Cups + Artist Drinks + Petty Cash`
- `Cash para Cofre = End Cash - Float`

**DOOR SUMMARY:**
| Campo | Notas |
|-------|-------|
| Float Inicial Door | default €50 |
| Contagem Final Caixa Door | inserir manualmente |
| Memberships Diárias (nº) | preço configurável, default €3 |
| Memberships Anuais (nº) | preço configurável, default €10 |
| Tickets vendidos (nº) + Preço € | |
| Pagamentos MB Door € | |
| Wages € | |
| Venue Fee € | |
| Pago ao Promoter € | |
| TO PAY | auto-calculado |
| Status | A Pagar / Pago |

Cálculos automáticos:
- `Total Memberships = (diárias × preço) + (anuais × preço)`
- `Total Tickets = qty × preço`
- `Door Revenue = memberships + tickets + MB door - wages - venue fee`
- `N. Entradas = diárias + anuais + tickets`

**TOTAIS:**
- `Total Revenue = Bar Revenue + Door Revenue`
- `IVA (23%) = Bar Revenue × 0.23` (só sobre o bar)
- `Revenue After Tax = Total Revenue - IVA`

Ao guardar: actualiza estado de caixa + mostra summary no Dashboard.

**Export:** botão por evento → CSV com todos os campos.

---

### 3. Stock

**Admin:** ver, adicionar, editar, apagar produtos  
**Staff:** só actualizar campo "Stock Bar" e "From Storage"

Tabela: Produto | Categoria | Armazém | Mín | Estado | P.Custo | P.Venda/serving | Fornecedor | Ações

Filtros: por Categoria + por Estado (Todos / Stock Baixo / Stock OK)

Estados:
- `atual < min` → badge **BAIXO** (red)
- `atual == min` → badge **ATENÇÃO** (yellow)  
- `atual > min` → badge **OK** (green)

#### Produtos pré-carregados (first run)

| Produto | Categoria | Min | Atual | Custo € | Venda € | Fornecedor | Servings |
|---------|-----------|-----|-------|---------|---------|------------|----------|
| Somersby 30L | Barril | 4 | 2 | 3.50 | 2.50 | Super Bock | 102 |
| Super Bock 50L | Barril | 6 | 3 | 2.50 | 3.00 | Super Bock | 170 |
| SuperBock 0% | Lata/Garrafa | 24 | 18 | 0.55 | 2.50 | Super Bock | 1 |
| Super Bock Stout | Lata/Garrafa | 24 | 37 | 0.55 | 3.00 | Super Bock | 1 |
| Coruja Can 33cl | Lata/Garrafa | 24 | 36 | 0.84 | 3.50 | Super Bock | 1 |
| Tinto Garrafa 75ml | Vinho | 12 | 9 | 4.50 | 3.50 | Super Bock | 3 |
| Branco Garrafa 75ml | Vinho | 12 | 5 | 4.50 | 3.50 | Super Bock | 3 |
| Jameson | Whiskey | 4 | 4 | 16.00 | 7.00 | Solbel | 14 |
| Jim Beam | Whiskey | 0 | 3 | 12.00 | 6.00 | Solbel | 14 |
| Four Roses Bourbon | Whiskey | 0 | 2 | 20.00 | 7.00 | Solbel | 14 |
| Grace O'Malley | Whiskey | 0 | 3 | 20.00 | 7.00 | Solbel | 14 |
| Absolut | Vodka | 6 | 6 | 14.00 | 6.00 | Solbel | 14 |
| Havana 3 | Rum | 4 | 4 | 12.50 | 6.00 | Solbel | 14 |
| Havana 7 | Rum | 1 | 1 | 21.90 | 6.00 | Solbel | 14 |
| CRF | Rum | 1 | 2 | 15.00 | 7.00 | Solbel | 14 |
| Bagaço | Outro | 1 | 1 | 8.00 | 5.00 | Solbel | 14 |

---

### 4. Caixa (Admin only)

6 caixas independentes:

| Caixa | Valor inicial | Notas |
|-------|--------------|-------|
| Fundo Caixa Bar | €50 | fixo |
| Fundo Caixa Door | €50 | fixo |
| Emergency Fund | €0 | créditos/débitos |
| Troco | €0 | créditos/débitos |
| Green Box | €0 | créditos/débitos |
| Weekly Payments | €0 | créditos/débitos |

**Registar Movimento:**
- Tipo: Crédito / Débito
- Caixa (dropdown)
- Montante €
- Data
- Descrição

Tabela histórico: Data | Caixa | Tipo | Montante | Descrição | [Apagar]

Export: todos os movimentos → CSV

---

### 5. Memberships (Admin only)

Stats: Total € mês | Total Anuais (count) | Total Diárias (count)

Registar por evento:
- Seleccionar evento (dropdown)
- Data
- Nº Diárias + Preço (default €3)
- Nº Anuais + Preço (default €10)
- Total auto-calculado

Tabela histórico: Data | Evento | Diárias | Anuais | Total € | [Apagar]

Export → CSV

---

### 6. Encomendas (Admin only)

**Lista automática:** produtos onde `atual < min`
- Mostra: Produto | Fornecedor | Atual | Mín | Qty a encomendar (`min - atual`)
- Botão "Encomendar" por produto → cria encomenda automaticamente

**Form manual:**
- Produto (dropdown)
- Fornecedor (auto-preenchido)
- Quantidade
- Estado: Pendente / Encomendado / Recebido

**Tabela encomendas:**
- Produto | Fornecedor | Qtd | Estado | Acções
- Botão "Marcar Encomendado"
- Botão "Marcar Recebido" → actualiza stock armazém automaticamente

Export → CSV

---

### 7. Resumo Eventos (Admin only)

Vista mensal por tabs (Jan, Fev, Mar...)

Tabela replicando estrutura do `RESUMO_EVENTOS.xlsx`:

| DATA | NOME EVENTO | N. ENTRADAS | MEMBER DIÁRIA | MEMBER ANUAL | INCOME DOOR | INCOME BAR | VENUE FEE | TOTAL | TICKETS | TO PAY | NOTAS |

Auto-populado a partir dos eventos guardados.

Export mês → CSV (estrutura idêntica ao Excel, separador ponto-e-vírgula)

---

### 8. Definições (Admin only)
- Alterar password Admin
- Alterar password Staff
- Preço default Membership Diária
- Preço default Membership Anual
- Reset de dados (com confirmação dupla)

---

## Exports CSV

- Separador: `;`
- Encoding: UTF-8 com BOM (para abrir correctamente no Excel PT)
- Datas: DD/MM/AAAA
- Valores: vírgula decimal (ex: `12,50`)
- Nome do ficheiro: `TIPO_AAAA-MM-DD.csv`
  - Exemplos: `EVENTO_2026-03-08.csv`, `CAIXA_2026-03.csv`, `RESUMO_MARCO_2026.csv`

---

## Workflow real (como era feito em Excel)

```
EVENTO:
1. Preencher BAR SUMMARY (fecho de caixa bar)
2. Preencher DOOR SUMMARY (entradas + memberships)
3. Preencher STOCK (com stock do evento anterior + armazém + supervisão bar)
→ App calcula totais automaticamente

PÓS-EVENTO:
4. Atualizar RESUMO EVENTOS (mês)
5. Atualizar CASH 2026 (estado das caixas)
→ App faz tudo automaticamente ao guardar

STOCK SEMANAL:
6. Ver produtos baixo mínimo
7. Criar encomendas por fornecedor
→ App mostra lista automática
```

---

## Ficheiros Excel de referência
- `CASH_2026.xlsx` — folhas: CASH, EMERGENCY FUND, TROCO, GREEN BOX, PAYMENTS WEEK
- `RESUMO_EVENTOS.xlsx` — folhas por mês com tabela de eventos
- `TEMPLATE_EVENTOS_2026.xlsx` — folhas: Summary, Stock NEW VERSION, NEW Bar Stock
- `CONTROLO_THE_STOCK_2026.xlsx` — folhas: Sheet9 (encomendas), NEW Bar Stock
- `2026_02_08_PARABE_NS_.xlsx` — exemplo de supervisão de stock por evento
