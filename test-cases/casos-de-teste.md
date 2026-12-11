
# Casos de Teste — My Demo App

## 1. Informações do projeto

- Aplicativo: My Demo App
- Versão: 2.3.0
- Plataforma: Android
- Tipo de teste: Teste manual
- Dispositivo: Android físico

## 2. Registro dos testes

### CT001 — Inicialização do aplicativo

| Campo | Resultado |
|---|---|
| Objetivo | Verificar a inicialização |
| Pré-condição | Aplicativo instalado |
| Passos | Abrir o aplicativo |
| Resultado esperado | Exibir o catálogo |
| Resultado obtido | Catálogo exibido |
| Status | APROVADO |

### CT002 — Detalhes do produto

| Campo | Descrição |
|---|---|
| Objetivo | Validar as informações do produto |
| Pré-condição | Aplicativo aberto no catálogo |
| Passos | Selecionar Mochila Sauce Labs Backpack |

**Resultado esperado:**
- Nome correto do produto.
- Preço correspondente ao catálogo.
- Imagem carregada corretamente.
- Descrição disponível.

**Resultado obtido:**

| Elemento | Resultado |
|---|---|
| Nome | Sauce Labs Backpack |
| Preço | US$ 29,99 |
| Imagem | Exibida corretamente |
| Descrição | Exibida corretamente |

**Status:** APROVADO


### CT003
## 3. Legenda de status

- APROVADO: comportamento esperado.
- REPROVADO: comportamento diferente do esperado.
- NÃO EXECUTADO: teste ainda não realizado.
- BLOQUEADO: impedido por alguma condição.
