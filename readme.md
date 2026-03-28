# Como executar o dashboard

Este guia explica como executar o dashboard localmente com Streamlit.

## 1) Pré-requisitos

- Python 3.10 ou superior instalado
- Terminal PowerShell
- Ficheiros de dados na mesma pasta do script:
  - `IP_data.xlsx`
  - `PTD_data.xlsx`

## 2) Instalar dependências

No PowerShell, dentro da pasta do projeto, execute um dos seguintes comandos:

```powershell
pip install -r requirements.txt
py -m pip install -r requirements.txt
```

## 3) Executar o dashboard

Na raiz do projeto, execute um dos seguintes comandos:

```powershell
streamlit run dashboard.py
py -m streamlit run dashboard.py
```

O Streamlit vai abrir automaticamente no browser. Se não abrir, copie o URL mostrado no terminal (normalmente `http://localhost:8501`).

## 4) Parar a aplicação

No terminal onde o dashboard está a correr, carregue em `Ctrl + C`.

## 5) Resolução rápida de problemas

- Erro de módulo em falta: execute novamente `pip install -r requirements.txt`.
- Erro ao ler Excel: confirme que `openpyxl` está instalado e que os ficheiros `IP_data.xlsx` e `PTD_data.xlsx` existem na raiz do projeto.
- Porta ocupada: execute com outra porta:

```powershell
streamlit run dashboard.py --server.port 8502
```
