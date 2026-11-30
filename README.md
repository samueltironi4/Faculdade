# ⚡ Jornada Elétrica 2027–2037

Landing page interativa que projeta a evolução acadêmica, profissional e financeira de um estudante que conclui o Ensino Médio em 2026 e ingressa na graduação de **Engenharia Elétrica em 2027**, acompanhando sua trajetória ano a ano até **2037**.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

---

## 📌 Visão Geral

O projeto organiza uma década de desenvolvimento em Engenharia Elétrica em uma experiência visual única, responsiva e sem necessidade de build ou back-end. O usuário pode explorar diferentes áreas de atuação, filtrar fases da carreira, comparar métricas em gráficos dinâmicos e acompanhar sua preparação inicial com um checklist persistente no navegador.

---

## ✨ Funcionalidades

### 1. Hero Futurista e KPIs Dinâmicos
- Interface temática de Engenharia Elétrica com detalhes de circuito em SVG.
- Indicadores de destaque atualizados em tempo real conforme a trilha de especialização selecionada.

### 2. Visão das 3 Grandes Fases
Estrutura a jornada completa em três macroetapas:
- **Cursando (2027–2031):** Ciclo básico, disciplinas profissionalizantes, iniciação científica, projetos práticos e estágio supervisionado.
- **Formado (2032–2034):** Registro profissional (CREA), ingresso como Engenheiro Júnior/Pleno, primeiras responsabilidades técnicas (ARTs) e especialização.
- **Carreira Estabilizada (2035–2037):** Atuação Sênior, liderança técnica ou gestão de projetos, consultoria e maior equilíbrio entre remuneração e qualidade de vida.

### 3. Seletor de Trilha de Especialização
Permite alternar entre diferentes áreas da Engenharia Elétrica, recalculando automaticamente em toda a página:
- Projeções salariais ano a ano;
- Nível de demanda de mercado;
- Competências técnicas e marcos esperados;
- Dados dos gráficos do dashboard.

### 4. Linha do Tempo Interativa (2027–2037)
- **Filtros por fase:** Isola rapidamente os anos de *Cursando*, *Formado* ou *Carreira Estabilizada*.
- **Barra deslizante (Slider):** Navegação fluida pelos 11 anos da trajetória.
- **Painel detalhado:** Exibe remuneração estimada, demanda, qualidade de vida, carga horária/rotina e marcos do ano selecionado.
- **Visão vertical completa:** Panorama contínuo de 2027 a 2037 para leitura rápida.

### 5. Dashboard de Projeções (Chart.js)
Dois gráficos interativos responsivos que reagem à trilha escolhida:
- **Evolução Salarial (2027–2037):** Curva de crescimento financeiro da graduação à consolidação profissional.
- **Qualidade de Vida × Demanda × Carga:** Comparativo multidimensional do equilíbrio pessoal e aquecimento do mercado ao longo do tempo.

### 6. Seção Diversos & Checklist do Calouro 2027
- Guia prático com recomendações complementares para quem vai começar a faculdade.
- **Checklist interativo:** Barra de progresso em tempo real com salvamento automático via `localStorage`, preservando o avanço entre recarregamentos da página.

---

## 🛠️ Tecnologias Utilizadas

- **HTML5:** Estrutura semântica em arquivo único (`index.html`).
- **CSS3:** Layout responsivo com Flexbox/Grid, variáveis CSS e elementos gráficos em SVG.
- **JavaScript (ES6+):** Manipulação do DOM, cálculos dinâmicos por trilha, controle da linha do tempo e persistência de estado com `localStorage`.
- **Chart.js (via CDN):** Renderização dos gráficos interativos do dashboard.

---

## 📂 Estrutura do Projeto

```text
.
├── index.html   # Aplicação completa (HTML, CSS e JavaScript integrados)
└── README.md    # Documentação do projeto
```

---

## 🚀 Como Executar

Por ser uma aplicação front-end estática em arquivo único, não requer instalação de dependências nem etapa de compilação.

### Opção 1: Abrir diretamente no navegador
1. Clone ou baixe este repositório.
2. Dê um duplo clique no arquivo `index.html` (ou arraste-o para o navegador de sua preferência).

> **Nota:** É necessário acesso à internet no carregamento para importar a biblioteca **Chart.js** e eventuais fontes via CDN.

### Opção 2: Rodar com um servidor local
Caso prefira servir o projeto via HTTP local:

```bash
# Usando Python 3
python -m http.server 8000

# Ou usando Node.js (npx)
npx serve .
```

Depois, acesse `http://localhost:8000` no navegador.

---

## 🎨 Personalização

Todo o conteúdo estruturado fica concentrado no bloco `<script>` do arquivo `index.html`, facilitando ajustes:

- **Salários e projeções:** Atualize os objetos de dados de cada ano (2027–2037) ou os multiplicadores de cada trilha para refletir a realidade regional.
- **Trilhas de especialização:** Adicione ou edite áreas (ex.: *Energias Renováveis*, *Automação e Controle*, *Sistemas de Potência*, *Eletrônica Embarcada*) no objeto de configuração das trilhas.
- **Checklist do Calouro:** Inclua ou remova itens diretamente na lista de tarefas padrão; o progresso será recalculado automaticamente.
- **Identidade visual:** Ajuste cores, fontes e contrastes nas variáveis CSS dentro de `:root`.

---

## ⚠️ Aviso sobre os Dados

As projeções de salários, demanda de mercado, carga de trabalho e qualidade de vida apresentadas na landing page têm caráter **ilustrativo e educacional**, baseando-se em tendências gerais da área de Engenharia Elétrica. Valores reais variam conforme região, porte da empresa, cenário econômico, domínio de idiomas e especializações individuais.

---

## 📄 Licença

Este projeto é de uso livre para fins educacionais e pessoais. Sinta-se à vontade para adaptar, melhorar e compartilhar.
