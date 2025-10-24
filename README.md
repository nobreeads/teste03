# Método Norueguês - Área de Membros

Área de membros completa e premium para o curso de xadrez **Método Norueguês**. Interface moderna estilo Netflix com sistema de progresso, módulos, extras e gamificação.

## Características

- Login universal com senha fixa
- Username personalizado salvo automaticamente
- 3 módulos principais estilo Netflix com links do Google Drive
- Sistema de Extras (Order Bumps) com desbloqueio por código
- Tracking de progresso com módulos e puzzles
- Sistema de conquistas/medalhas
- FAQ completo
- Configurações com políticas expansíveis
- Widget de suporte WhatsApp flutuante
- Design dark premium com paleta dourada/tecnológica
- Totalmente responsivo

## Tecnologias

- React + TypeScript
- Vite
- Tailwind CSS
- localStorage para persistência
- Lucide React para ícones

## Como Rodar o Projeto

### Instalação

```bash
npm install
```

### Desenvolvimento

```bash
npm run dev
```

O projeto estará disponível em `http://localhost:5173`

### Build para Produção

```bash
npm run build
```

Os arquivos otimizados estarão na pasta `dist/`

## Configuração

### 1. Senha de Acesso

A senha padrão é **metodo2025**. Para alterar, edite o arquivo `src/config.ts`:

```typescript
export const FIXED_PASSWORD = "metodo2025";
```

### 2. Informações de Suporte

Configure o WhatsApp e email de suporte em `src/config.ts`:

```typescript
export const SUPPORT_WHATSAPP = "+5511960769833";
export const SUPPORT_EMAIL = "descomplicaxadrezz@gmail.com";
```

### 3. Módulos e Links do Drive

Os 3 módulos estão configurados em `src/config.ts`. Para alterar os links do Google Drive ou informações dos módulos:

```typescript
export const MODULES = [
  {
    id: 1,
    title: "Módulo 1 – Fundamentos do Método Norueguês",
    description: "Descrição do módulo...",
    driveUrl: "https://drive.google.com/drive/folders/SEU_ID_AQUI",
    image: "URL_DA_IMAGEM"
  },
  // ... mais módulos
];
```

**Dica:** Use imagens do Pexels para manter o visual premium. As URLs já estão configuradas mas você pode substituir.

### 4. Extras (Order Bumps)

Configure os produtos extras em `src/config.ts`:

```typescript
export const EXTRAS = [
  {
    productId: "tabuleiro01",
    title: "Tabuleiro Digital Premium",
    description: "Descrição do produto",
    price: "R$ 47,00",
    checkoutUrl: "https://pay.kiwify.com.br/SEU_CHECKOUT",
    unlockCode: "TAB01-UNLOCK",
    image: "URL_DA_IMAGEM"
  },
  // ... mais produtos
];
```

#### Como funciona o sistema de desbloqueio:

1. O aluno clica em "Comprar Agora" e é redirecionado para o checkout (Kiwify/Hotmart/etc)
2. Após a compra, **você deve enviar o código de desbloqueio por email** (use automação do seu checkout)
3. O aluno insere o código no campo "Inserir código de liberação"
4. O produto é desbloqueado e fica salvo no localStorage

**Importante:** O envio do código por email NÃO é automático neste frontend. Você precisa configurar no seu platform de checkout (Kiwify, Hotmart, etc) para enviar o código ao comprador.

### 5. Puzzles de Xadrez

Configure os puzzles em `src/config.ts`:

```typescript
export const PUZZLES = [
  {
    id: "puzzle1",
    title: "Mate em 2 - Clássico",
    description: "Brancas jogam e dão mate em 2 lances",
    difficulty: "Fácil",
    fen: "...",
    solution: ["Qxf7+", "Kd8", "Qf8#"]
  },
  // ... mais puzzles
];
```

### 6. FAQ

Edite as perguntas e respostas em `src/config.ts`:

```typescript
export const FAQ_DATA = [
  {
    question: "Como funciona o acesso ao curso?",
    answer: "Resposta..."
  },
  // ... mais perguntas
];
```

### 7. Políticas

As políticas (Termos de Uso, Privacidade, Reembolso) estão em `src/config.ts` na constante `POLICIES`. Edite conforme necessário.

## Testando o Sistema

### Testar Login

1. Acesse a aplicação
2. Escolha qualquer username (ex: "CarlosXadrez")
3. Digite a senha: **metodo2025**
4. O username será salvo e preenchido automaticamente nas próximas visitas

### Testar Progresso

1. Navegue até "Aulas"
2. Clique em um módulo
3. Clique em "Marcar como Concluído"
4. Volte ao Dashboard para ver o progresso atualizado

### Testar Desbloqueio de Extras

1. Navegue até "Extras"
2. Insira um dos códigos de teste (ex: `TAB01-UNLOCK`)
3. Clique em "Liberar"
4. O produto será desbloqueado

**Códigos de teste padrão:**
- `TAB01-UNLOCK` - Tabuleiro Digital
- `REP01-UNLOCK` - Repertório de Aberturas
- `MAST01-UNLOCK` - Masterclass Finais
- `ANA01-UNLOCK` - Análise Personalizada

### Testar Puzzles

1. Navegue até "Progresso"
2. Clique em qualquer puzzle não concluído
3. Ele será marcado como resolvido

## Armazenamento de Dados

Todos os dados são salvos no **localStorage** do navegador:

- `mn_user` - Username atual
- `mn_progress_<username>` - Progresso (módulos e puzzles)
- `mn_unlocked_<username>` - Produtos desbloqueados

### Redefinir Dados

Os usuários podem redefinir seu progresso em **Configurações > Redefinir Progresso**.

## Deploy

### Opção 1: Vercel

1. Faça push do projeto para o GitHub
2. Conecte o repositório no [Vercel](https://vercel.com)
3. Deploy automático

### Opção 2: Netlify

1. Build: `npm run build`
2. Suba a pasta `dist/` no [Netlify](https://netlify.com)

### Opção 3: Servidor Próprio

1. Build: `npm run build`
2. Suba os arquivos da pasta `dist/` para seu servidor
3. Configure o servidor para redirecionar todas as rotas para `index.html` (SPA)

## Estrutura do Projeto

```
src/
├── components/           # Componentes React
│   ├── Login.tsx        # Tela de login
│   ├── Sidebar.tsx      # Menu lateral
│   ├── Header.tsx       # Cabeçalho com username
│   ├── Dashboard.tsx    # Tela inicial
│   ├── Aulas.tsx        # Cards Netflix dos módulos
│   ├── Extras.tsx       # Produtos extras
│   ├── Progresso.tsx    # Tracking de progresso
│   ├── FAQ.tsx          # Perguntas frequentes
│   ├── Configuracoes.tsx # Configurações e políticas
│   └── SupportWidget.tsx # Widget WhatsApp
├── utils/
│   └── storage.ts       # Funções localStorage
├── config.ts            # TODAS as configurações
├── App.tsx              # Componente principal
└── index.css            # Estilos globais
```

## Personalizando o Design

### Cores

Edite as cores em `src/config.ts` ou diretamente nos componentes:

- Background: `#070707` / `#0b0c0f`
- Cards: `#1f1f23` / `#262628`
- Dourado: `#D4AF37` / `#b78f2b`
- Verde CTA: `#18A65B`

### Fontes

As fontes estão configuradas em `src/index.css`:
- **Poppins** - Títulos
- **Inter** - Corpo do texto

## Suporte e Contato

Para dúvidas sobre o código ou customizações:

- WhatsApp: +55 11 96076-9833
- Email: descomplicaxadrezz@gmail.com

## Checklist de Lançamento

Antes de colocar no ar, verifique:

- [ ] Senha de acesso configurada
- [ ] Links do Google Drive atualizados
- [ ] URLs de checkout dos Extras configuradas
- [ ] Códigos de desbloqueio definidos
- [ ] WhatsApp e email de suporte atualizados
- [ ] FAQ revisado e completo
- [ ] Políticas (Termos, Privacidade, Reembolso) revisadas
- [ ] Imagens dos módulos e extras configuradas
- [ ] Testado em mobile e desktop
- [ ] Build de produção gerado e testado

## Licença

Projeto desenvolvido sob demanda. Todos os direitos reservados.
