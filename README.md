# 💰 Family Finance ERP

Sistema de **gestão financeira familiar** que roda direto no navegador.
Arquivo único, sem servidor, sem instalação, sem cadastro — e funciona offline.

### 👉 Acesse: **https://ramaxrondoncom-create.github.io/family-finance-erp/**

---

## ✨ O que ele faz

| Módulo | Função |
|---|---|
| 📊 **Dashboard** | Receitas, despesas, saldo, saúde financeira, evolução de 6 meses, vencimentos e alertas |
| 💵 **Receitas** | Salários, freelances e benefícios por pessoa, categoria e conta |
| 💸 **Despesas** | À vista, débito, pix, boleto e crédito — com **parcelamento de centavos exatos** |
| 🏦 **Dívidas** | Juros simples, saldo devedor, progresso e registro de parcelas pagas |
| 💳 **Cartões** | Limites, uso e **fatura estimada por mês** com as parcelas de cada compra |
| 🏛️ **Contas** | Saldo consolidado (inicial + receitas − saídas) |
| 📦 **Estoque** | Despensa e casa: mínimo, validade, valor e reposição automática |
| 🛒 **Compras** | Lista com prioridade, subtotais e marcação do que já foi comprado |
| 🏠 **Patrimônio** | Valor de compra × atual com variação percentual |
| 📈 **Relatórios** | Por categoria, grupo e pessoa; evolução de 12 meses; impressão |
| ⚙️ **Configurações** | Pessoas, categorias, estatísticas, backup e limpeza |

### Destaques técnicos

- **PWA instalável** — no celular, "Adicionar à tela de início" cria um ícone próprio
- **Funciona offline** — service worker guarda o app em cache
- **Começa 100% vazio** — guia de primeiros passos no dashboard
- **Categoria na hora** — digite uma nova direto no formulário
- **Gráficos em SVG** gerados em código, sem bibliotecas externas
- **Responsivo** — celular, tablet e computador

---

## 📱 Como usar no celular

1. Abra o link no navegador do celular
2. Menu do navegador → **Adicionar à tela de início**
3. Pronto: vira um app com ícone próprio, abrindo em tela cheia

---

## 💾 Seus dados

Os dados ficam **no navegador do seu aparelho** (`localStorage`), não em servidor.

| ✅ Vantagens | ⚠️ Atenção |
|---|---|
| Ninguém acessa seus dados | Não sincroniza entre aparelhos |
| Funciona sem internet | Limpar os dados do navegador apaga tudo |
| Grátis, sem conta | Cada navegador tem seu próprio conjunto |

**Faça backup:** use **⬇️ Exportar dados** (barra lateral ou Configurações).
O arquivo `.json` gerado é sua cópia — importe em qualquer aparelho com
**⬆️ Importar dados**.

---

## 🚀 Tecnologia

- **Um arquivo** `index.html` (~113 KB) com HTML, CSS e JavaScript puros
- **Zero dependências**, zero CDN, zero build
- **PWA**: `manifest.webmanifest` + `sw.js` para instalação e modo offline
- **Hospedagem**: GitHub Pages (grátis, HTTPS automático)

---

## 📂 Estrutura

```
index.html              ← a aplicação inteira
manifest.webmanifest    ← identidade do app (nome, ícones, cores)
sw.js                   ← service worker (offline)
icon-192.png            ← ícones
icon-512.png
apple-touch-icon.png
favicon-32.png
favicon-64.png
.nojekyll               ← evita processamento do Jekyll no Pages
```

---

## 🛠️ Rodar localmente

Basta dar **duplo clique em `index.html`** — funciona offline.
Para testar como site (com service worker e instalação PWA), use um servidor:

```bash
# na pasta do projeto
python -m http.server 8000
# abra http://localhost:8000
```

O service worker só funciona via `http://` ou `https://` (não em `file://`).

---

## 📄 Licença

Uso livre para fins pessoais e educacionais.
