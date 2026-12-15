# 📊 Guia Passo a Passo: Como Personalizar e Publicar Seu Portfólio de Análise de Dados

Bem-vindo(a) ao seu roteiro de edição! Você não precisa ser desenvolvedor(a) front-end para ter um portfólio elegante, organizado e estratégico. Como analista de dados, o seu maior diferencial está na **clareza do raciocínio**, na **qualidade da limpeza e da análise** e na **capacidade de contar uma história que ajude na tomada de decisão** — e este site foi feito para destacar exatamente isso.

Aqui você vai entender **o que acontece por trás dos panos** e **onde clicar e alterar** para deixar o site com a sua cara, conectar seus projetos do GitHub e publicar no **GitHub Pages**.

---

## 1. Como Tudo Funciona por Trás dos Panos (Sem Mistério)

Pense no seu portfólio como um **dashboard bem estruturado**:

* **O arquivo `index.html` é a estrutura e o conteúdo:** ele guarda seus textos (nome, biografia, links), a estrutura visual da página e a lista dos seus projetos.
* **O bloco `<style>` (lá no topo do `index.html`) é a identidade visual:** define cores, fontes, bordas, espaçamentos e como a tela se adapta ao celular ou computador.
* **O bloco `<script>` (lá embaixo do `index.html`) é o motor interativo:** faz o menu abrir no celular, troca os slides dos projetos, filtra por categoria (SQL, Python, Dashboard, Limpeza & EDA), abre/fecha as setinhas (`▾`) dos blocos expansíveis e atualiza o contador de projetos automaticamente.
* **O GitHub Pages é o "palco" gratuito:** ele lê o seu `index.html` no repositório e transforma esse código em um site público na internet.

---

## 2. Onde Clicar para Editar Diretamente no GitHub

Você pode editar tudo direto pelo navegador, sem instalar nada no computador:

1. Acesse o seu repositório do portfólio no GitHub (normalmente `SEU-USUARIO.github.io`).
2. Clique no arquivo **`index.html`** na lista de arquivos.
3. No canto superior direito do bloco de código, clique no **ícone de lápis** (**Edit this file**).
4. Altere apenas o que você deseja (veja os mapas exatos nas próximas seções).
5. Role até o fim ou clique no botão verde **`Commit changes...`** no canto superior direito.
6. Na janela que abrir, deixe marcado **Commit directly to the `main` branch** e clique em **`Commit changes`**.
7. Aguarde cerca de **30 segundos a 2 minutos** e abra o link do seu site em uma **aba anônima** (`Ctrl + Shift + N` no Windows/Linux ou `Cmd + Shift + N` no Mac).

> **Dica de analista de dados:** sempre teste em aba anônima para garantir que não está vendo uma versão antiga salva no cache do navegador e que qualquer recrutador veja exatamente o que você vê.

---

## 3. Mapa de Edição: Onde Trocar Cada Informação

Abaixo está o guia exato de onde mexer dentro do `index.html`. Use `Ctrl + F` (ou `Cmd + F`) no editor do GitHub para localizar rapidamente cada trecho.

### A. Título da Aba do Navegador
Procure por `<title>` logo no início do arquivo:

```html
<title>Jenniffer Mota | Portfólio de Análise de Dados</title>
```

* **O que trocar:** substitua `Jenniffer Mota | Portfólio de Análise de Dados` pelo **Seu Nome | Portfólio de Análise de Dados**. É o texto que aparece na aba do navegador e nos favoritos.

---

### B. Nome no Menu Superior
Procure por `<!-- ================= MENU RESPONSIVO ================= -->` e localize:

```html
<span class="brand-dot"></span>
<span>Jenniffer Mota • Dados</span>
```

* **O que trocar:** troque `Jenniffer Mota • Dados` pelo seu nome ou nome + área (ex.: `Lucas Ribeiro • Analytics`).

---

### C. Apresentação Principal (Hero), Biografia e Links de Contato
Procure por `<!-- ================= HERO ================= -->`. É o primeiro bloco que a pessoa vê ao abrir o site (aquela "primeira impressão dos 30 segundos"):

1. **Título principal (`<h1>`):**
   ```html
   <h1>Olá, eu sou <span>Jenniffer Mota</span>.<br>Clareza e dados que guiam decisões.</h1>
   ```
   * Troque `Jenniffer Mota` pelo seu nome e ajuste a frase se quiser reforçar o seu foco (ex.: `Dados limpos, insights claros e decisões seguras.`).

2. **Parágrafo de apresentação (`<p>` logo abaixo do `<h1>`):**
   ```html
   <p>
     [EDITAR: Escreva aqui uma apresentação curta sua como analista de dados e o que você gosta de resolver.]
   </p>
   ```
   * Escreva de **2 a 3 linhas objetivas**: quem você é, quais problemas gosta de investigar e qual valor entrega com análise de dados.

3. **Links de GitHub, LinkedIn e E-mail (`.social-row`):**
   ```html
   <div class="social-row">
     <a href="https://github.com/jennimotaa" target="_blank" rel="noopener">GitHub</a>
     <span>•</span>
     <a href="https://www.linkedin.com/in/jenniffermota" target="_blank" rel="noopener">LinkedIn</a>
     <span>•</span>
     <a href="mailto:[EDITAR:seu-email@exemplo.com]">E-mail</a>
   </div>
   ```
   * **Atenção dupla aqui:** troque tanto o endereço dentro de `href="..."` quanto o endereço de e-mail após `mailto:`. Não apague as aspas `""`.

4. **Cartão lateral de resumo (`.hero-card`):**
   * O número de projetos (`#kpiCount`) é preenchido **sozinho** pelo JavaScript de acordo com quantos projetos você colocar na lista.
   * Nos blocos `[EDITAR]` logo abaixo, coloque suas **2 ferramentas principais** (ex.: `SQL` e `Python`, ou `SQL` e `Power BI`).

---

### D. Seção "Sobre Mim & Como Analiso Dados" (Blocos Expansíveis)
Procure por `<!-- ================= SOBRE & PROCESSO EM ACCORDION ================= -->`:

* **Primeiro bloco expansível (`Sobre Mim, Competências & Desafios`):**
  * Troque o texto de `[EDITAR: Escreva aqui sua biografia...]` pela sua história (sua transição de carreira ou base anterior, o que te motiva em dados e como você pensa).
  * Troque o texto após **Desafios & processo:** por um desafio real de análise (como lidar com valores nulos, bases sem documentação ou perguntas vagas) e como você resolveu.
  * Nos `<span class="tag">`, atualize suas **ferramentas e competências** (ex.: `SQL`, `Python (pandas)`, `Excel`, `Power BI`, `Estatística Descritiva`, `Git & GitHub`).

* **Segundo bloco expansível (`Meu Processo de Análise em 4 Etapas`):**
  * Já vem com 4 etapas pensadas para analistas de dados (*Pergunta de Negócio*, *Limpeza & Validação*, *Exploração & Cruzamentos*, *Comunicação & Ação*). Você pode refinar as palavras para refletir o seu próprio jeito de trabalhar.

---

### E. Como Adicionar e Editar Seus Projetos do GitHub (A Parte Mais Importante!)

Role até o final do arquivo e procure por:

```javascript
const PROJECTS = [
```

Tudo que aparece no **slide**, nos **filtros**, no **contador** e na **lista expansível com setinha (`▾`)** vem dessa lista chamada `PROJECTS`. Você **não precisa duplicar HTML** para criar um novo projeto — basta adicionar um bloco `{ ... }` dentro de `PROJECTS`.

Veja o modelo de um projeto e o que cada campo significa:

```javascript
  {
    id: 1,
    title: "Análise de Churn e Retenção de Clientes",
    category: "Python",
    filterGroup: ["Python", "Limpeza & EDA"],
    summary: "Identificação de padrões de cancelamento e tratamento de dados faltantes em base de assinaturas.",
    problem: "A empresa notou queda na retenção após o 2º mês, mas não sabia quais perfis cancelavam mais.",
    process: "Limpei nulos e datas inconsistentes com pandas, criei coortes mensais e comparei comportamento de uso.",
    impact: "Mapeei os segmentos com maior risco e propus ações focadas nos primeiros 30 dias.",
    tools: ["Python", "pandas", "Análise de Cohort"],
    repoUrl: "https://github.com/SEU-USUARIO/nome-do-repositorio"
  }
```

#### O que cada campo faz:
* **`id`**: um número único para cada projeto (`1`, `2`, `3`...). Não repita o mesmo número em dois projetos.
* **`title`**: o nome do seu projeto. Aparece no slide e no cabeçalho expansível.
* **`category`**: a categoria principal exibida na etiqueta do projeto (ex.: `"SQL"`, `"Python"`, `"Dashboard"`, `"Limpeza & EDA"`).
* **`filterGroup`**: define em quais botões de filtro o projeto vai aparecer quando alguém clicar no topo da lista. Use exatamente os nomes dos botões existentes (`"SQL"`, `"Python"`, `"Dashboard"`, `"Limpeza & EDA"`). Se o botão for `"Todos"`, ele já aparece automaticamente.
* **`summary`**: resumo curto (1 frase). Aparece logo abaixo do título no bloco fechado, ajudando a pessoa a decidir se quer clicar na setinha `▾` para ler mais.
* **`problem`**: qual era a dor, pergunta ou contexto de negócio?
* **`process`**: o que você fez na prática (limpeza de nulos/duplicatas, joins, cálculos, gráficos, validações)?
* **`impact`**: qual foi o resultado, insight principal, recomendação ou aprendizado? *(Dica: se não houver número oficial de empresa, mostre o que você descobriu, qual regra de negócio validou ou qual melhoria propôs).*
* **`tools`**: lista de tags de ferramentas/técnicas usadas no projeto. Sempre coloque cada item entre aspas e separado por vírgula.
* **`repoUrl`**: **cole aqui o link real do repositório do seu projeto no GitHub** (ex.: `https://github.com/jennimotaa/analise-vendas-sql`).

#### Como adicionar um 2º, 3º, 4º ou 5º projeto?
1. Vá até o final do primeiro projeto, logo após a chave de fechamento `}`.
2. Digite uma **vírgula `,`** (se esquecer a vírgula entre dois projetos, o JavaScript dá erro e a lista não carrega!).
3. Cole o novo bloco com o próximo `id` (`2`, `3`, etc.) e o link do novo repositório.

Exemplo com **dois projetos**:

```javascript
const PROJECTS = [
  {
    id: 1,
    title: "Primeiro Projeto",
    category: "SQL",
    filterGroup: ["SQL"],
    summary: "Resumo do primeiro projeto.",
    problem: "Problema do primeiro projeto.",
    process: "Processo do primeiro projeto.",
    impact: "Resultado do primeiro projeto.",
    tools: ["SQL", "Excel"],
    repoUrl: "https://github.com/SEU-USUARIO/repo-1"
  },
  {
    id: 2,
    title: "Segundo Projeto",
    category: "Python",
    filterGroup: ["Python", "Limpeza & EDA"],
    summary: "Resumo do segundo projeto.",
    problem: "Problema do segundo projeto.",
    process: "Processo do segundo projeto.",
    impact: "Resultado do segundo projeto.",
    tools: ["Python", "pandas"],
    repoUrl: "https://github.com/SEU-USUARIO/repo-2"
  }
];
```

---

## 4. Como Trocar as Cores do Site (Sem Quebrar Nada)

No topo do `index.html`, dentro da tag `<style>`, existe um bloco chamado `:root`. Ele funciona como uma **caixa de tintas centralizada**:

```css
:root {
  --bg: #070d19;
  --card: rgba(15, 25, 44, 0.9);
  --card-hover: rgba(21, 35, 61, 0.96);
  --inner-bg: rgba(7, 13, 25, 0.72);
  --text: #f1f5f9;
  --muted: #94a3b8;
  --primary: #22d3ee;
  --primary-2: #818cf8;
  --accent-glow: rgba(34, 211, 238, 0.14);
  --border: rgba(148, 163, 184, 0.16);
  --success: #34d399;
}
```

Você pode usar **códigos hexadecimais** (como `#22d3ee`, `#38bdf8`, `#a855f7`, `#f59e0b`). Veja o que cada variável controla:

* **`--bg`**: cor de fundo principal da página.
* **`--card`**: cor de fundo dos blocos (slide, itens expansíveis, cards).
* **`--text`**: cor do texto principal (mantenha clara sobre fundo escuro para boa leitura).
* **`--muted`**: cor dos textos secundários e descrições.
* **`--primary`** e **`--primary-2`**: as duas cores principais de destaque (botões, setas, etiquetas, títulos em gradiente).
* **`--success`**: cor usada para destacar resultados/conclusões.

### 3 Paletas Prontas para Você Testar (Só Troque `--primary` e `--primary-2`)
1. **Ciano + Índigo (padrão atual — tecnologia e clareza):**
   * `--primary: #22d3ee;`
   * `--primary-2: #818cf8;`
2. **Esmeralda + Teal (fresco, confiável e analítico):**
   * `--primary: #10b981;`
   * `--primary-2: #2dd4bf;`
3. **Âmbar / Dourado + Coral (quente, criativo e marcante):**
   * `--primary: #f59e0b;`
   * `--primary-2: #fb7185;`

---

## 5. Checklist Rápido Antes de Compartilhar Seu Link

Antes de mandar o link do seu portfólio para recrutadores, colegas ou na revisão da aula, confira:

* [ ] Meu nome, bio, e-mail, LinkedIn e GitHub estão atualizados (sem nenhum `[EDITAR: ...]` esquecido)?
* [ ] Todos os links (`repoUrl`, LinkedIn, GitHub, e-mail) abrem corretamente e não levam a páginas privadas ou quebradas?
* [ ] Cada projeto explica **o que foi feito e por que importa**, e não apenas "fiz um notebook"?
* [ ] Testei o site no **computador** e no **celular** (ou reduzindo a largura da janela do navegador) para ver se o menu e os blocos expansíveis estão confortáveis de ler?
* [ ] Já tenho um plano para **continuar atualizando** o portfólio conforme concluir novos projetos?

---

## 6. Dica de Ouro para a Sua Jornada como Analista de Dados

Seu portfólio não precisa nascer gigantesco para ser excelente. Comece com **os projetos que você já tem no GitHub**, caprichando na explicação do problema, do tratamento dos dados e do raciocínio. Depois, use a prática de **revisar, pedir feedback e iterar** para evoluir cada projeto com calma e consistência.
