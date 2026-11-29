# Gerador de Cartões — cards de detalhes de livros

> Aplicação web que gera **cards em imagem (PNG) com a ficha técnica de livros**: número de páginas, formato, peso, editora, acabamento e ISBN. Os dados podem ser digitados um a um ou importados de uma planilha CSV, e cada card pode ser baixado individualmente.

🔗 **Acesse o projeto:** [gerador-de-cards.vercel.app](https://gerador-de-cards.vercel.app)

![Tela inicial](docs/screenshots/home.png)

---

## Sobre o projeto

O gerador foi pensado para quem precisa produzir em série as imagens de "Detalhes do livro" usadas em páginas de produto (lojas, catálogos, redes sociais). Tudo roda no navegador: não há backend nem banco de dados, e os livros cadastrados ficam apenas na memória da página (somem ao recarregar).

A tela é dividida em três abas:

### ✍️ Adicionar manualmente
Um formulário com os seis campos do card: **Número de páginas**, **Formato**, **Peso**, **Editora**, **Acabamento** e **ISBN**.
- Todos os campos são obrigatórios; o livro só é adicionado quando todos estão preenchidos.
- Depois de adicionar, o formulário é limpo para o próximo cadastro.

### 📄 Importar planilha
Importa vários livros de uma vez a partir de um arquivo `.csv` (ou `.txt`).
- O arquivo deve ter uma linha de cabeçalho e **6 colunas na ordem**: Páginas, Formato, Peso, Editora, Acabamento, ISBN.
- O separador (`;` ou `,`) é detectado automaticamente pela primeira linha.
- O botão **Baixar Template** gera um `template-livros.csv` de exemplo (com BOM UTF-8, para abrir certo no Excel).
- Linhas com menos de 6 colunas são ignoradas; se nenhuma linha for válida, aparece uma mensagem de erro.

![Importar planilha](docs/screenshots/importar-planilha.png)

### 🖼️ Lista de livros e geração do card
Cada livro cadastrado aparece com seus dados e uma prévia do card, desenhado em um `<canvas>` de **1143 × 1650 px**.
- O card tem o título "Detalhes do livro" e um ícone para cada campo (ícones PNG em `public/icons/`). Se os ícones não carregarem, o card é desenhado com emojis no lugar.
- **Baixar Card** salva a imagem como `livro-<ISBN>.png`.
- O botão de lixeira remove o livro da lista.

![Lista de livros](docs/screenshots/lista-de-livros.png)

Exemplo de card gerado (dados fictícios):

<img src="docs/screenshots/cartao-gerado.png" alt="Card gerado" width="320">

---

## Tecnologias utilizadas

| Categoria | Tecnologia |
| --- | --- |
| Framework | [Next.js 15](https://nextjs.org/) (App Router) + [React 19](https://react.dev/) |
| Linguagem | [TypeScript 5](https://www.typescriptlang.org/) |
| Estilo | [Tailwind CSS 3.4](https://tailwindcss.com/) + [tailwindcss-animate](https://github.com/jamiebuilds/tailwindcss-animate) |
| Componentes | [shadcn/ui](https://ui.shadcn.com/) sobre [Radix UI](https://www.radix-ui.com/) (Tabs, Card, Input, Button, Alert, Badge...) |
| Ícones | [Lucide React](https://lucide.dev/) na interface; PNGs próprios no card |
| Fonte | [Geist](https://vercel.com/font) |
| Geração da imagem | [Canvas API](https://developer.mozilla.org/pt-BR/docs/Web/API/Canvas_API) do navegador |
| Deploy | [Vercel](https://vercel.com/) |

---

## Estrutura

```
app/
├── layout.tsx           # Layout raiz (metadados e fonte Geist)
├── page.tsx             # Página única: abas e estado da lista de livros
└── globals.css          # Tailwind e variáveis de tema do shadcn/ui

components/
├── book-form.tsx        # Formulário de cadastro manual
├── file-upload.tsx      # Importação de CSV e download do template
├── book-list.tsx        # Lista de livros cadastrados
├── book-card.tsx        # Desenho do card no canvas e download do PNG
└── ui/                  # Componentes do shadcn/ui

public/
└── icons/               # Ícones PNG desenhados no card

hooks/                   # Hooks do shadcn/ui (toast, mobile)
lib/utils.ts             # Helper cn() para classes Tailwind
docs/screenshots/        # Capturas de tela usadas neste README
```

---

## Como rodar localmente

Pré-requisitos: **Node.js 18.18 ou superior** e **npm** (o repositório também tem `pnpm-lock.yaml`, se preferir o pnpm).

```bash
# Clonar o repositório
git clone https://github.com/Guilhermee19/gerador-de-cartoes.git
cd gerador-de-cartoes

# Instalar as dependências
npm install

# Subir o servidor de desenvolvimento
npm run dev
```

Depois, abra `http://localhost:3000/`.

Não há variáveis de ambiente: o projeto não usa backend nem serviços externos.

### Outros comandos

| Comando | Descrição |
| --- | --- |
| `npm run build` | Gera a versão de produção em `.next/` |
| `npm start` | Serve a versão de produção (depois do build) |

---

## Autor

Desenvolvido por **[Guilherme](https://github.com/Guilhermee19)**.
