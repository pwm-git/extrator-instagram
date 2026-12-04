# 📊 Extrator de Engajamento – Instagram Orgânico

Ferramenta web que lê a exportação CSV de conteúdo do Meta Business Suite e calcula, em segundos, o engajamento dos posts **orgânicos** do Instagram, com exportação em Excel e PDF.

🔗 **Acesse:** [extrator-instagram.vercel.app](https://extrator-instagram.vercel.app)

![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

<!--
  Espaço para print: salve uma captura da tela em docs/tela-inicial.png
  e troque este comentário por:
  ![Tela do Extrator de Engajamento](docs/tela-inicial.png)
  Dica: use um CSV de exemplo, sem dados de clientes.
-->

---

## O problema

A exportação do Meta Business Suite mistura tudo no mesmo arquivo: posts da própria conta, collabs publicados por outros perfis, posts impulsionados e linhas de total. As datas vêm no formato americano e não existe uma taxa de engajamento pronta.

Montar esse relatório à mão em planilha leva tempo e abre espaço para erro. O extrator faz a limpeza e o cálculo automaticamente, sempre com a mesma regra.

## Funcionalidades

- **Upload por arrastar e soltar** ou clique, aceitando `.csv`, `.tsv` e `.txt`, com detecção automática do separador (vírgula, ponto e vírgula, tab ou barra vertical).
- **Leitura inteligente das colunas:** reconhece os nomes em português e em inglês (Alcance/Reach, Curtidas/Likes etc.), primeiro pelo nome exato e depois por trecho do nome.
- **Detecção da conta principal:** identifica o perfil que mais aparece no arquivo e separa os posts de outras contas (collabs).
- **Somente orgânico:** exclui posts impulsionados ou patrocinados, posts com alcance zero e linhas de total. Os excluídos aparecem numa lista com o motivo de cada um.
- **Datas no padrão brasileiro:** descobre se o arquivo usa mês/dia ou dia/mês e converte tudo para `dd/mm/aaaa`.
- **Cálculo de engajamento:** por post e consolidado do período.
- **Tabela interativa** com filtros por formato (Reels, Carrosséis, Imagens e Stories), linha de total e faixas de cor por desempenho.
- **Painel com 4 indicadores:** posts orgânicos, alcance total, interações totais e engajamento do período.
- **Exportação em Excel (.xlsx)** com duas abas: *Posts Orgânicos* (ordenada por engajamento, com total) e *Resumo por Formato*.
- **Exportação em PDF** em paisagem, com os indicadores no topo e a tabela completa colorida.
- **Privacidade:** todo o processamento acontece no navegador. Nenhum dado é enviado a servidores.

## Regras de cálculo

| Item | Regra |
|---|---|
| Interações | Curtidas + Comentários + Compartilhamentos + Salvamentos. Se o arquivo não trouxer esse detalhe, usa a coluna Interações. |
| Engajamento do post | Interações ÷ Alcance × 100 |
| Engajamento do período | Soma das interações ÷ soma do alcance × 100 |
| Faixas de cor | 🟢 5% ou mais · 🟡 de 2% a 5% · 🔴 abaixo de 2% |

## Tecnologias

- **HTML5, CSS3 e JavaScript puro**, sem framework e sem etapa de build
- [PapaParse](https://www.papaparse.com/) para ler o CSV
- [SheetJS](https://sheetjs.com/) para gerar o Excel
- [jsPDF](https://github.com/parallax/jsPDF) e [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) para gerar o PDF
- **Vercel** para publicação, com deploy automático a cada envio ao GitHub

## Como usar

1. No Meta Business Suite, exporte o relatório de conteúdo do Instagram em CSV.
2. Abra o [extrator](https://extrator-instagram.vercel.app) e arraste o arquivo para a área de upload.
3. Confira a conta detectada, os posts mantidos e a lista de excluídos.
4. Use os filtros para ver um formato específico.
5. Clique em **Exportar Excel** ou **Gerar PDF**.

## Como rodar localmente

```bash
git clone https://github.com/pwm-git/extrator-instagram.git
cd extrator-instagram
```

Depois, abra o `index.html` no navegador. As bibliotecas são carregadas por CDN, então é preciso estar conectado à internet.

## Decisões técnicas

- **JavaScript puro em um único arquivo:** a ferramenta é leve, abre em qualquer navegador e é publicada como site estático, sem dependências para instalar.
- **Processamento 100% no navegador:** os dados de desempenho das contas nunca saem do computador de quem usa.
- **Mapeamento de colunas em duas etapas:** primeiro busca o nome exato e só depois procura por trecho do nome. Assim a ferramenta continua funcionando quando o Meta muda o nome de uma coluna ou exporta em outro idioma.
- **Escolha da coluna de data por amostragem:** o código testa as primeiras linhas de cada coluna candidata e fica com a que tem mais valores com cara de data.
- **Segurança no conteúdo exibido:** as legendas dos posts passam por escape de HTML antes de aparecer na tabela, evitando que um texto do arquivo seja interpretado como código.
- **PDF compatível com a fonte padrão:** emojis e acentos são tratados antes de gerar o PDF, para o texto não sair corrompido.
- **Download sem servidor:** os arquivos são gerados em memória e baixados com `Blob` e `URL.createObjectURL`.

## Estrutura

```
extrator-instagram/
├── index.html                                   # interface, estilos e toda a lógica
├── Resumo Extrator de Engajamento Instagram.pdf # resumo do projeto
└── README.md
```

## Autora

Feito por **Pamela**, estrategista digital e desenvolvedora front-end.

[GitHub](https://github.com/pwm-git) · [LinkedIn](https://www.linkedin.com/in/pamelawmoraes)
