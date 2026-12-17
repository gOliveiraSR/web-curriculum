# Currículo em HTML & CSS (Print-Ready / ATS-Friendly)

Template minimalista de currículo desenvolvido em HTML5 semântico e CSS3 puro, projetado para ser versionado com Git, customizado diretamente no código e exportado em PDF (formato A4) pelo próprio navegador — sem depender de editores gráficos ou ferramentas de build.

> **Nota sobre os dados:** os arquivos deste repositório utilizam exclusivamente conteúdo fictício de preenchimento, servindo como modelo público sem exposição de informações pessoais.

---

## Motivação

Ferramentas tradicionais de edição de currículo dificultam o controle de versão, a manutenção de variações por vaga e a padronização tipográfica. Construir o documento como uma página web estática permite:

- **Versionamento real** de histórico e ajustes de layout via Git.
- **Customização rápida** de paleta e tipografia usando variáveis CSS.
- **Exportação confiável em PDF vetorial**, mantendo o texto selecionável e leve.
- **Compatibilidade com sistemas ATS**, priorizando semântica limpa em vez de layouts rígidos em tabelas ou gráficos.

---

## Recursos e Decisões Técnicas

- **HTML5 semântico:** hierarquia estruturada com `<main>`, `<header>`, `<section>` e `<article>` para facilitar a leitura por humanos e parsers automáticos (ATS).
- **Zero dependências externas:** não utiliza frameworks, pré-processadores, JavaScript externo nem CDNs de fontes (`system-ui` nativa). Funciona 100% offline.
- **Layout calibrado para A4 (`@page` e `@media print`):** pré-visualização em tela com proporções físicas de folha A4 (`210mm × 297mm`), controle de quebra de bloco (`break-inside: avoid`) e remoção automática do botão de impressão ao gerar o PDF.
- **Tema centralizado em `:root`:** cores e família tipográfica isoladas em CSS Custom Properties para facilitar alterações de estilo sem mexer na marcação.

---

## Estrutura do Projeto

```text
curriculo-html-css/
├── index.html   # Estrutura semântica e conteúdo de exemplo
├── style.css    # Estilos de tela, variáveis de tema e regras de impressão A4
└── README.md    # Documentação do projeto
```

---

## Como Usar

### 1. Clonar e abrir localmente

```bash
git clone [https://github.com/seu-usuario/curriculo-html-css.git](https://github.com/seu-usuario/curriculo-html-css.git)
cd curriculo-html-css
```

Abra o arquivo `index.html` diretamente em qualquer navegador moderno (não é necessário servidor local).

### 2. Editar o conteúdo

Para manter seus dados reais fora de um repositório público, recomenda-se duplicar o arquivo principal (por exemplo, `index-local.html`) e adicioná-lo ao `.gitignore`, mantendo apenas o `index.html` fictício rastreado pelo Git.

### 3. Exportar para PDF

1. Clique no botão **Salvar / Imprimir PDF** no canto inferior direito (ou pressione `Ctrl + P` / `Cmd + P`).
2. Ajuste as opções de impressão do navegador:
   - **Destino:** Salvar como PDF
   - **Tamanho do papel:** A4
   - **Margens:** Nenhuma *(o espaçamento real é controlado pelo CSS)*
   - **Cabeçalhos e rodapés:** Desmarcado *(evita URL e data nas bordas)*
   - **Gráficos de segundo plano:** Marcado *(garante preservação fiel de cores e bordas)*

---

## Personalização Rápida

As configurações visuais ficam concentradas no início de `style.css`, no seletor `:root`:

| Variável | Função |
| :--- | :--- |
| `--primary` | Cor dos títulos principais |
| `--accent` | Cor de destaque (subtítulo, divisória do cabeçalho, títulos de seção e botão) |
| `--text` | Cor do corpo do texto |
| `--muted` | Cor de informações secundárias (datas e links de contato) |
| `--border` | Cor das linhas divisórias das seções |
| `--bg-page` | Fundo da janela do navegador durante a visualização em tela |
| `--bg-sheet` | Fundo da folha A4 |
| `--font-main` | Pilha de fontes do sistema utilizada no documento |

---

## Publicação Opcional (GitHub Pages)

Caso queira hospedar uma versão demonstrativa (ou uma cópia com os dados que você deseja tornar públicos):

1. Acesse **Settings → Pages** no repositório do GitHub.
2. Em **Source**, selecione **Deploy from a branch**, escolha a branch `main` e a pasta `/ (root)`.
3. Após a publicação, a página ficará acessível em `https://seu-usuario.github.io/curriculo-html-css/`.

---

## Licença

Distribuído sob a licença GPL-3.0. Sinta-se livre para usar, adaptar e redistribuir como modelo.
