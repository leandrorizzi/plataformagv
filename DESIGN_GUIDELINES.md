# Design Guidelines - 7 On Platform

## 🔧 Correção Crítica - Aplicação de Classes de Tema

**IMPORTANTE**: Classes de tema (`theme-fybot`, `dark`, etc.) devem ser aplicadas no `document.documentElement` (HTML root), **NÃO** no `document.body`.

**Motivo**: Os tokens CSS (`:root`) vivem no `<html>`, então `getComputedStyle(document.documentElement)` precisa ler as classes do mesmo elemento.

```tsx
// ✅ CORRETO
const root = document.documentElement;
root.classList.add('theme-fybot');

// ❌ ERRADO
const body = document.body;
body.classList.add('theme-fybot');
```

## Border Radius Padrão
- **Todos os elementos**: `border-radius: 6px`
- **Botões, cards, inputs, menus**: Usar sempre 6px
- **Evitar**: `rounded-lg`, `rounded-xl`, `rounded-full`
- **Classes recomendadas**: `rounded-[6px]` ou custom CSS

## Bordas
- **Espessura padrão**: `border-width: 0.5px`
- **Aplicar em**: Cards, botões, inputs, containers
- **Classes**: `border-[0.5px]`

## Shadows por Tema
### 7 On Theme
- **Cor**: Amarela (`#FFA726` / `hsl(36 97% 58%)`)
- **Intensidade**: 0.1-0.2 opacity
- **Card Normal**: `0 2px 8px -2px hsl(36 97% 58% / 0.1)`
- **Card Hover**: `0 4px 12px -2px hsl(36 97% 58% / 0.2)`

### FyBOT Theme  
- **Cor**: Verde (`#55FFAB` / `hsl(154 100% 67%)`)
- **Intensidade**: 0.1-0.2 opacity
- **Card Normal**: `0 2px 8px -2px hsl(154 100% 67% / 0.1)`
- **Card Hover**: `0 4px 12px -2px hsl(154 100% 67% / 0.2)`

## Cores de Fundo
### Temas Claros (7 On e FyBOT)
- **Token**: `--background`
- **HSL**: `0 0% 96.1%`
- **HEX**: `#F5F5F5`
- **Justificativa**: branco suave que reduz fadiga visual sem perder clareza

## Gradientes
- **Direção**: `linear-gradient(135deg, cor1, cor2)` (0% → 100%)
- **7 On**: `linear-gradient(135deg, hsl(36 97% 58%), hsl(350 66% 33%))`
- **FyBOT**: `linear-gradient(135deg, hsl(154 100% 67%), hsl(197 100% 42%))`

## Animações
- **Transições suaves**: `var(--transition-smooth)`
- **Hover effects**: Scale 1.02, translateY(-2px)
- **Classes utilitárias**: `.hover-scale`, `.story-link`

## iOS Safari Viewport Fix (Global)
- **Aplicado globalmente**: `html` e `body` no `index.css`
- **Dynamic Viewport**: `min-height: 100dvh` + `-webkit-fill-available`
- **WebKit Detection**: `@supports (-webkit-touch-callout: none)` para iOS específico
- **Compatibilidade**: Safari real, notch, barra inferior dinâmica
- **Elimina necessidade**: de `.ios-sidebar-fix` em páginas individuais
- **Testado**: iPhone real com Safari mobile
- **Scroll Suave**: `-webkit-overflow-scrolling: touch` no body

## 🔒 O que **NÃO** deve ser usado no projeto

### ❌ NUNCA usar:

**Cores hardcoded:**
- 🚫 `#911D30`, `#ffffff`, `text-white`, `bg-black`, etc.
- ✅ Use sempre: `hsl(var(--primary))`, `hsl(var(--foreground))`, etc.

**Height viewport problemático:**
- 🚫 `height: 100vh` ou `min-h-screen` em containers principais (quebra layout no iOS)
- ✅ Use: `100dvh` com fallback para `-webkit-fill-available` no CSS global

**Border radius incorreto:**
- 🚫 `rounded-xl`, `rounded-full`, `rounded-lg` em botões e cards
- ✅ Use: `border-radius: 6px` (padrão leve e sem excesso)

**Bordas grossas:**
- 🚫 `border: 1px` ou `border-solid` por padrão
- ✅ Use: `border-width: 0.5px` com tokens e `border-border`

**Position fixed problemático:**
- 🚫 `position: fixed` em wrappers principais
- ✅ Prefira `sticky` ou layout fluido

**Shadows genérico:**
- 🚫 Shadow padrão do Tailwind (`shadow-md`, `shadow-lg`)
- ✅ Use `box-shadow` customizado por tema: `brand`, `accent`, `glow`, etc.

**Abstrações conflitantes de tema:**
- 🚫 `useBrandCustomization`, `WhiteLabelThemeContext` e `next-themes` usados ao mesmo tempo
- ✅ Sistema de tema unificado via `UnifiedThemeProvider`

**Componentes sem tokens globais:**
- 🚫 Botão que não usa `btn-primary`, mas aplica cor, radius e sombra manual
- ✅ Todos os componentes devem usar classes do design system

**Código experimental:**
- 🚫 Testes de tema ou rotas experimentais deixadas no projeto
- ✅ Todas as páginas devem ser reais e limpas

**Nomenclaturas misturadas:**
- 🚫 PascalCase, camelCase, kebab-case misturados
- ✅ Use apenas `kebab-case` em rotas e arquivos

## 📊 Checklist de Auditoria para Dashboards

### ✅ Tokens e Identidade Visual
- [ ] **Cores**: Usar apenas tokens (`hsl(var(--primary))`, nunca `#fff` ou `#000`)
- [ ] **Fundos**: Cards sempre com `bg-card`, nunca `bg-white` ou `bg-muted/30`
- [ ] **Textos**: `text-foreground` para títulos, `text-muted-foreground` para subtítulos
- [ ] **Bordas**: `border-border` com `border-[0.5px]`
- [ ] **Radius**: `rounded-[6px]` em todos os elementos
- [ ] **Shadows**: Usar `shadow-[var(--shadow-card)]` por tema

### 📱 Mobile Responsivo
- [ ] **Gráficos**: Margens `left: 0, right: 10` para alinhamento correto
- [ ] **YAxis width**: Entre 30-35px para não cortar números
- [ ] **KPIs**: Fontes responsive (`text-sm sm:text-lg`)
- [ ] **Grid**: `grid-cols-2 sm:grid-cols-4` para melhor adaptação
- [ ] **Padding**: Consistente entre cards e gráficos

### 🎨 Dark/Light Mode
- [ ] **Compatibilidade**: Testar ambos os temas
- [ ] **Contraste**: Verificar legibilidade em ambos os modos
- [ ] **Gráficos**: Usar tokens para cores de linhas e barras
- [ ] **Tooltip**: `bg-popover` com `border-border`

### 🧹 Limpeza Visual
- [ ] **CartesianGrid**: Remover para gráficos mais limpos
- [ ] **Elementos**: Sem hardcoded colors ou estilos inline
- [ ] **Espaçamento**: Margens consistentes em mobile e desktop
- [ ] **Performance**: ChartContainer otimizado

### 📐 Contexto do projeto:
- Plataforma white label, com suporte a múltiplas marcas
- Escalável para **milhares de clientes logados simultaneamente**
- Suporte a: variações de identidade visual, troca de tema em tempo real, caching inteligente, responsividade mobile-first, PWA standalone, arquitetura limpa