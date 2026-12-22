# 🍣 Loja Zap

## Projeto online: <https://shadcn-loja-sushi.vercel.app/>

Aplicação de cardápio digital para uma loja de sushi, desenvolvida com **Next.js**, **React** e **TypeScript**, com catálogo de produtos, carrinho de compras e finalização do pedido pelo **WhatsApp**.

O projeto permite navegar pelas categorias do cardápio, montar o pedido no carrinho e enviar os dados de entrega direto para o WhatsApp da loja, sem cadastro e sem pagamento online.

---

## 💡 Observações

- Aplicação desenvolvida utilizando o **Next.js App Router**.
- Catálogo com 36 produtos divididos em 4 categorias: combos, sushis, temakis e bebidas.
- Gerenciamento de estado global do carrinho e do checkout utilizando **Zustand**.
- Checkout em etapas (dados do cliente, endereço e envio), com formulários validados por **React Hook Form** e **Zod**.
- Pedido finalizado gerando uma mensagem formatada e abrindo o link do **WhatsApp** da loja.
- **Demonstração:** o deploy de portfólio usa um número de WhatsApp fictício (`5521999999999`), então o checkout abre o WhatsApp nesse número de exemplo e não chega a uma loja real. Para usar de verdade, basta trocar a variável `NEXT_PUBLIC_ZAP` pelo número da loja.
- Componentes de interface construídos com **shadcn/ui** e ícones do **Lucide**.
- Tema claro e escuro com **next-themes**.
- Feedback visual ao adicionar itens ao carrinho utilizando **Sonner** (toasts).
- Interface responsiva, com skeleton de carregamento nos produtos.

---

## 🚀 Tecnologias Utilizadas

### Front-end

- ▲ **Next.js 16** – Framework React para construção da aplicação.
- ⚛️ **React 19** – Biblioteca para construção de interfaces.
- 🟦 **TypeScript 5** – Tipagem estática para maior segurança e organização do código.
- 🎨 **Tailwind CSS 4** – Framework CSS baseado em classes utilitárias.
- 🧩 **shadcn/ui** – Componentes de interface reutilizáveis e acessíveis.
- 🖼️ **Lucide** – Biblioteca de ícones.
- 🌗 **next-themes** – Alternância entre tema claro e escuro.
- 🔔 **Sonner** – Notificações toast ao interagir com o carrinho.

### Gerenciamento de estado e formulários

- 🔄 **Zustand** – Estado global do carrinho e das etapas do checkout.
- 📝 **React Hook Form** – Controle dos formulários do checkout.
- ✅ **Zod** – Validação dos dados de cliente e endereço.
- 💬 **WhatsApp (wa.me)** – Envio do pedido formatado para a loja.

### Qualidade de código

- 🧹 **Biome** – Lint e formatação do código.

---

## 🛠️ Funcionalidades

- Catálogo de produtos organizado em abas por categoria:
  - Combos
  - Sushis
  - Temakis
  - Bebidas
- Cards de produto com imagem, nome e preço.
- Adição de itens ao carrinho com feedback visual (toast).
- Indicação no card de quantos itens daquele produto já estão no carrinho.
- Carrinho lateral (sidebar) com:
  - Lista de itens do pedido
  - Controle de quantidade de cada item
  - Remoção de itens
  - Valor total atualizado em tempo real
- Checkout em etapas:
  - Nome do cliente
  - Endereço de entrega (rua, número, complemento, bairro, cidade e estado)
  - Envio do pedido
- Validação dos formulários com mensagens de erro por campo.
- Geração automática da mensagem do pedido com nome, endereço e itens.
- Envio do pedido para o WhatsApp da loja com um clique.
- Alternância entre tema claro e escuro.
- Skeleton de carregamento enquanto os produtos são exibidos.
- Interface responsiva para celular e desktop.

---

## 👨‍💻 Autor

Desenvolvido por [Kleber Rodrigues](https://github.com/kleber-ar).

[Repositório no GitHub](https://github.com/kleber-ar/shadcn-loja)
