Frontend de Análise de Vendas
Este é um frontend completo para análise de dados de vendas, permitindo cadastro manual de vendas, visualização de métricas através de gráficos interativos e exportação dos dados.

Funcionalidades
Cadastro de Vendas: Formulário intuitivo para adicionar produtos, preços e quantidades

Análise em Tempo Real: Geração automática de gráficos e métricas de desempenho

Visualização de Dados:

Gráfico de ranking de produtos mais vendidos

Gráfico de faturamento por produto

Gráfico de preço médio por produto

Exportação de Dados: Download dos dados em formato CSV

Design Responsivo: Interface adaptável para desktop e dispositivos móveis

Tecnologias Utilizadas
HTML5, CSS3 e JavaScript puro

Chart.js para visualização de gráficos

Design moderno com interface intuitiva

Como Usar
Abra o arquivo index.html em qualquer navegador moderno

Preencha o formulário com:

Nome do produto

Preço unitário

Quantidade vendida

Clique em "Adicionar Venda" para incluir na lista

Após adicionar várias vendas, clique em "Analisar Vendas"

Visualize os gráficos e métricas geradas

Use "Download CSV" para exportar os dados

Estrutura do Projeto
text
frontend-vendas/
│
├── index.html          # Página principal
├── README.md           # Este arquivo
└── assets/             # (Opcional) Pasta para recursos adicionais
    ├── css/
    ├── js/
    └── images/
Personalização
Para conectar com sua API Spring Boot:

Edite a variável apiUrl no código JavaScript

Descomente a linha sendToAPI(vendas)

Comente a linha simulateAnalysis(vendas)

Requisitos
Navegador moderno com suporte a:

JavaScript ES6+

Canvas API (para gráficos)

Blob API (para download de arquivos)

Licença
Este projeto está sob a licença MIT.

