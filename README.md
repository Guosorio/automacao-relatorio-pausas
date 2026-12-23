# Automação Genesys Cloud — Relatório de Pausas

Automação RPA em Python que acessa o **Genesys Cloud** com Playwright, exporta o relatório diário de pausas dos agentes em CSV e atualiza automaticamente a aba **Base** de uma planilha Excel que alimenta o dashboard.

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?logo=python&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-Chromium-2EAD33?logo=playwright&logoColor=white)
![Excel](https://img.shields.io/badge/Excel-xlwings-217346?logo=microsoftexcel&logoColor=white)

## O que o script faz

1. Faz login no Genesys Cloud (Microsoft) usando Playwright, com perfil de navegador persistente e local.
2. Abre o **Espaço de trabalho de análises**, seleciona a data alvo e solicita a exportação do relatório de pausas.
3. Baixa o CSV em `downloads/` (layout `;`, 18 colunas, duração `HH:MM:SS`).
4. Valida o cabeçalho e as linhas do CSV — se algo mudar, a planilha **não** é alterada.
5. Faz backup rotativo do Excel (mantém os 5 backups mais recentes em `backup_excel/`).
6. Atualiza a aba `Base` via **xlwings**: remove as linhas do(s) dia(s) presentes no CSV, insere os dados novos nas colunas `B:S` (coluna `A` mantém a fórmula `=INT(B)`) e confere o total de linhas do dia antes de salvar.

## Data extraída

- Antes de `HORA_CORTE` (padrão **10h**): extrai o **dia anterior**.
- A partir de `HORA_CORTE`: extrai o **dia atual**.
- A data é ajustada no painel do Genesys pelas setas de navegação até o dia alvo.

## Estrutura

| Arquivo / pasta | Descrição |
| --- | --- |
| `auto.py` | Script principal (login, exportação, tratamento do CSV e atualização do Excel) |
| `downloads/` | CSVs baixados do Genesys |
| `backup_excel/` | Cópias de segurança rotativas da planilha antes de cada atualização |
| `sessao_browser/` | Pasta auxiliar de sessão do navegador (não deve ser versionada — veja abaixo) |

## Requisitos

- Python 3.10+
- Google Chrome/Chromium (gerenciado pelo Playwright)
- Microsoft Excel instalado na máquina (necessário para o `xlwings`)
- Dependências:

```bash
pip install playwright python-dotenv xlwings
playwright install chromium
```

## Configuração (`.env`)

Crie um `.env` na raiz do projeto:

```env
GENESYS_LOGIN=seu_usuario
GENESYS_SENHA=sua_senha

# Opcionais
HEADLESS=0          # 1 para rodar sem interface visível
HORA_CORTE=10       # antes dessa hora extrai ontem; a partir dela, hoje
ABA_BASE=Base       # aba do Excel que recebe os dados
EXCEL_PAUSAS=\\servidor\pasta\Pausas Vero - Outubro.xlsx
```

> O local da sessão do Chromium é forçado para `%LOCALAPPDATA%\genesys_sessao_browser` (pasta local), pois o Chromium trava quando o perfil fica em pasta de rede.

## Como usar

```bash
# Fluxo completo: acessa o Genesys, baixa o CSV e atualiza o Excel
python auto.py

# Apenas atualiza o Excel com o CSV mais recente de downloads/
python auto.py --so-excel

# Apenas atualiza o Excel com um CSV específico
python auto.py --so-excel caminho\para\arquivo.csv
```

## Segurança e boas práticas

- Nunca versione o `.env` nem a pasta `sessao_browser/` — ela contém cookies e dados de sessão do navegador.
- A pasta `downloads/`, os backups do Excel e a planilha de destino podem conter dados de agentes; mantenha-os fora do Git.
- Se uma execução falhar no meio, o script salva um print (`erro_*.png`) para diagnóstico e não salva a planilha.
