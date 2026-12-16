# Instruções para agentes

## Contexto mínimo com fokus-rag (piloto)

Antes de abrir muitos arquivos do repositório, recupere só o necessário com `fokus ask "<pergunta>"`, executado na raiz. A CLI vem do repositório `jorgewreis/fokus-rag` (clonar e `pip install -e .`).

```bash
export FOKUS_DIR="$PWD/.fokus"      # estado e índice locais, ignorados pelo Git
export FOKUS_SESSION="minha-sessao" # mesmo valor no ask e no feedback
fokus ask "pergunta"
fokus feedback --all-useful         # ou --useful ids --irrelevant ids --insufficient --excessive
fokus solved "problema" --answer "solução verificada"
fokus stats
```

No PowerShell (Windows):

```powershell
$env:FOKUS_DIR = "$PWD\.fokus"
$env:FOKUS_SESSION = "minha-sessao"
fokus ask "pergunta"
```

### Estado e privacidade

- Este repositório é público. Durante o piloto, o estado aprendido (`store.json`) e o índice (`index.sqlite`) ficam apenas na máquina local, em `.fokus/`, que o `.gitignore` ignora. Não faça commit deles aqui.
- A alternativa futura é guardar o estado em `state/fokus-law-ondemand/` dentro do clone do fokus-rag, apontando `FOKUS_DIR` para essa pasta. Hoje o `.gitignore` do fokus-rag ignora `state/*` e só libera `state/fokus/`; essa pasta só pode ser versionada lá se o projeto for liberado explicitamente. Não altere essa regra durante o piloto.
- Não grave segredos, dados pessoais nem informação processual sigilosa nas perguntas ou nas soluções. Para não gravar o texto literal das soluções, use `FOKUS_STORE_TEXT=0`.
- Sem `FOKUS_SESSION`, a última consulta fica associada ao processo pai; se o `feedback` rodar em outro processo, ele pode não encontrá-la.
- O fokus-rag não dispensa a leitura integral do arquivo que será editado.
