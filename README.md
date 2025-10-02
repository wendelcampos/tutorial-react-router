# 🚀 Projeto React Router - Exploração de Roteamento

Este projeto foi desenvolvido para explorar e demonstrar as funcionalidades do **React Router v7**, uma das bibliotecas mais populares para implementação de roteamento em aplicações React.

## 📋 Sobre o Projeto

Este projeto é uma aplicação React que implementa um sistema de roteamento completo, demonstrando diferentes conceitos e funcionalidades do React Router, incluindo:

- ✅ Roteamento básico
- ✅ Rotas aninhadas (Nested Routes)
- ✅ Parâmetros de rota dinâmicos
- ✅ Query parameters
- ✅ Navegação programática
- ✅ Página 404 (Not Found)
- ✅ Layout compartilhado

## 🛠️ Tecnologias Utilizadas

- **React 19.1.1** - Biblioteca JavaScript para construção de interfaces
- **React Router 7.0.2** - Biblioteca para roteamento em React
- **TypeScript** - Superset do JavaScript com tipagem estática
- **Vite** - Build tool e bundler moderno
- **CSS** - Estilização das páginas

## 📁 Estrutura do Projeto

```
src/
├── components/
│   └── Layout/
│       ├── index.tsx          # Componente de layout compartilhado
│       └── styles.css         # Estilos do layout
├── pages/
│   ├── Home.tsx              # Página inicial
│   ├── Products.tsx          # Página de produtos
│   ├── Details.tsx           # Página de detalhes do produto
│   └── NotFound.tsx          # Página 404
├── routes/
│   └── appRoutes.tsx         # Configuração das rotas
├── main.tsx                  # Ponto de entrada da aplicação
└── main.css                  # Estilos globais
```

## 🚦 Funcionalidades Implementadas

### 1. **Roteamento Básico**
- Rota principal (`/`) - Página Home
- Rota de produtos (`/products`) - Lista de produtos
- Rota de detalhes (`/details/:id`) - Detalhes de um produto específico

### 2. **Rotas Aninhadas (Nested Routes)**
- Layout compartilhado com header e footer
- Uso do componente `<Outlet />` para renderizar páginas filhas
- Estrutura hierárquica de rotas

### 3. **Parâmetros Dinâmicos**
- Captura de parâmetros da URL usando `useParams()`
- Exemplo: `/details/1` onde `1` é o ID do produto

### 4. **Query Parameters**
- Uso de `useSearchParams()` para capturar parâmetros de consulta
- Exemplo: `/products?category=tvs`

### 5. **Navegação Programática**
- Navegação via JavaScript usando `useNavigate()`
- Botões que redirecionam para outras páginas
- Navegação para página anterior com `navigate(-1)`

### 6. **Página 404**
- Rota catch-all (`*`) para páginas não encontradas
- Tratamento de rotas inválidas

## 🔧 Como Executar o Projeto

### Pré-requisitos
- Node.js (versão 16 ou superior)
- npm ou yarn

### Instalação
```bash
# Clone o repositório
git clone <url-do-repositorio>

# Entre no diretório do projeto
cd react-router

# Instale as dependências
npm install
```

### Executar em Desenvolvimento
```bash
npm run dev
```

O projeto estará disponível em `http://localhost:5173`

### Build para Produção
```bash
npm run build
```

### Preview da Build
```bash
npm run preview
```

## 📚 Conceitos do React Router Demonstrados

### 1. **BrowserRouter**
```tsx
import { BrowserRouter } from 'react-router'

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <BrowserRouter>
      <AppRoutes />
    </BrowserRouter>
  </StrictMode>,
)
```

### 2. **Configuração de Rotas**
```tsx
import { Route, Routes } from "react-router";

export function AppRoutes() {
  return (
    <Routes>
      <Route path="/" element={<Layout />}>
        <Route path="/" index element={<Home />} />
        <Route path="/products" element={<Products />} />
        <Route path="/details/:id" element={<Details />} />
      </Route>
      <Route path="*" element={<NotFound />} />
    </Routes>
  )
}
```

### 3. **Layout com Outlet**
```tsx
import { Outlet } from "react-router"

export function Layout() {
  return (
    <div>
      <header>Header fixo</header>
      <Outlet /> {/* Renderiza as páginas filhas */}
      <footer>Footer fixo</footer>
    </div>
  )
}
```

### 4. **Hooks do React Router**

#### `useNavigate()` - Navegação Programática
```tsx
import { useNavigate } from "react-router"

export function Home() {
  const navigate = useNavigate()

  function goToProducts() {
    navigate("/products")
  }

  return (
    <button onClick={goToProducts}>
      Ver Produtos
    </button>
  )
}
```

#### `useParams()` - Parâmetros da URL
```tsx
import { useParams } from "react-router"

export function Details() {
  const { id } = useParams()
  
  return (
    <div>
      <h1>Produto ID: {id}</h1>
    </div>
  )
}
```

#### `useSearchParams()` - Query Parameters
```tsx
import { useSearchParams } from "react-router"

export function Products() {
  const [searchParams] = useSearchParams()
  const category = searchParams.get("category")

  return (
    <div>
      {category && <p>Categoria: {category}</p>}
    </div>
  )
}
```

## 🎯 Exemplos de Navegação

### Links Diretos
```tsx
<a href="/products">Produtos</a>
<a href="/products?category=tvs">TVs</a>
<a href="/details/1">Produto 1</a>
```

### Navegação Programática
```tsx
// Ir para uma página específica
navigate("/products")

// Voltar para a página anterior preservando p historico de navegação
navigate(-1)

// Ir para frente no histórico
navigate(1)
```

## 🔍 Rotas Disponíveis

| Rota | Descrição | Parâmetros |
|------|-----------|------------|
| `/` | Página inicial | - |
| `/products` | Lista de produtos | `?category=tvs` (opcional) |
| `/details/:id` | Detalhes do produto | `:id` (obrigatório) |
| `*` | Página 404 | - |

## 🎨 Funcionalidades da Interface

- **Header Fixo**: Saudação personalizada
- **Navegação**: Links e botões para diferentes páginas
- **Footer Fixo**: Informações de direitos autorais
- **Responsividade**: Layout adaptável
- **Tratamento de Erros**: Página 404 para rotas inválidas

## 📖 Aprendizados

Este projeto demonstra os conceitos fundamentais do React Router:

1. **Configuração básica** com BrowserRouter
2. **Estrutura de rotas** com Routes e Route
3. **Rotas aninhadas** para layouts compartilhados
4. **Parâmetros dinâmicos** para páginas dinâmicas
5. **Query parameters** para filtros e busca
6. **Navegação programática** para melhor UX
7. **Tratamento de rotas inválidas** com página 404

## 🚀 Próximos Passos

Para expandir este projeto, você pode implementar:

- [ ] Autenticação e rotas protegidas
- [ ] Lazy loading de componentes
- [ ] Breadcrumbs de navegação
- [ ] Animações de transição entre páginas
- [ ] Integração com API para dados dinâmicos
- [ ] Testes unitários para as rotas
- [ ] SEO com React Helmet

## 📄 Licença

Este projeto é apenas para fins educacionais e demonstração das funcionalidades do React Router.

---

**Desenvolvido com ❤️ usando React Router v7**
