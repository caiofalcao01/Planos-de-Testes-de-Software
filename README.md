# 🛒 Módulo de Checkout - Testes de Software & QA

Projeto de garantia de qualidade (QA) para o módulo de checkout de um e-commerce em Node.js. O projeto abrange a identificação de regras de negócio, criação de matriz de rastreabilidade (GOT), execução de testes manuais e automatizados, e refatoração do código com correção de bugs.

---

## 📌 Informações do Projeto

* **Sistema:** E-Commerce Node.js
* **Versão:** 1.1.8
* **Ambiente Execução:** Node.js v18 / Jest
* **Responsável QA:** Caio Falcão

---

## 🛠️ Tecnologias Utilizadas

* **Node.js** - Ambiente de execução JavaScript
* **Jest** - Framework de testes automatizados em JavaScript
* **npm** - Gerenciador de pacotes

---

## 📋 Regras de Negócio

* **Cálculo do Subtotal:** Multiplicação da quantidade pelo preço de cada item.
* **Validação de Entrada:** Lançar o erro `"Carrinho inválido"` caso o carrinho esteja vazio (`[]`), algum item possua quantidade $\le 0$ ou preço $< 0$.
* **Desconto de Cupom:** Se o cupom for `"PROMO10"`, aplicar 10% de desconto sobre o subtotal.
* **Regra de Frete:** Frete grátis ($R\$\ 0,00$) para subtotais $\ge R\$\ 100,00$. Caso contrário, taxa fixa de $R\$\ 15,00$.
* **Arredondamento:** O valor total final deve ter exatamente 2 casas decimais.

---

## 📊 Matriz GOT (Guia de Ordem de Testes)

| ID | Cenário / Regra | Dados de Entrada | Resultado Esperado | Status Inicial | Status Final |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CT-01** | Frete Grátis na borda | Item: R$ 100.00; Qtd: 1; Cupom: null | Total: 100.00 | ❌ Falhou | ✅ Passou |
| **CT-02** | Aplicação de Cupom 10% | Item: R$ 50.00; Qtd: 1; Cupom: "PROMO10" | Total: 60.00 | ❌ Falhou | ✅ Passou |
| **CT-03** | Quantidade Negativa | Item: R$ 10.00; Qtd: -2; Cupom: null | Erro: "Carrinho inválido" | ✅ Passou | ✅ Passou |
| **CT-04** | Arredondamento Centavos | Item: R$ 33.333; Qtd: 1; Cupom: null | Total: 48.33 | ❌ Falhou | ✅ Passou |
| **CT-05** | Carrinho Vazio | Item: []; Cupom: null | Erro: "Carrinho inválido" | ✅ Passou | ✅ Passou |
| **CT-06** | Frete Pago (< R$ 100) | Item: R$ 80.00; Qtd: 1; Cupom: null | Total: 95.00 | ✅ Passou | ✅ Passou |

---

## 🐛 Bugs Identificados e Soluções

### Bug 1: Ausência de validação para preço negativo e quantidade zerada/negativa
* **Incorreção:** A função não validava itens individuais no *loop*, permitindo valores incorretos.
* **Correção:** Adicionada validação por item durante o processamento do subtotal.
```javascript
if (itens[i].quantidade <= 0 || itens[i].preco < 0) {
  throw new Error("Carrinho inválido");
}
