# Plateia

Rede social de roleplay num único ficheiro (`index.html`). Escolhes um mundo, publicas posts e stories, e as personagens reagem, publicam, mandam DMs e conversam em grupos.

## Publicar no GitHub Pages

1. Cria um repositório novo no GitHub (por exemplo `plateia`).
2. Carrega o `index.html` (e este README) com **Add file → Upload files** e faz commit.
3. Vai a **Settings → Pages**. Em *Source* escolhe **Deploy from a branch**, branch `main`, pasta `/ (root)`, e carrega em **Save**.
4. Passado um minuto, a app fica em `https://<o-teu-utilizador>.github.io/plateia/`.

## Ligar a IA

Fora do Claude, a app usa uma IA à tua escolha. Configuras em **Perfil → Conta → Ligar a IA** (também aparece na primeira abertura).

- **Anthropic (Claude):** chave de console.anthropic.com, paga por utilização. Modelos por defeito: `claude-haiku-5-5` e `claude-sonnet-5-5`.
- **Compatível com OpenAI:** qualquer serviço com a API `/chat/completions`.
  - OpenRouter: endereço `https://openrouter.ai/api/v1`, chave de openrouter.ai, e escreves o nome do modelo. Tem alguns modelos gratuitos.
  - Groq e outros fornecedores: usa o endereço e o nome de modelo que eles indicam.
  - Ollama ou LM Studio no teu computador (gratuito, sem chave): endereço `http://localhost:11434/v1` para o Ollama. Arranca o Ollama com `OLLAMA_ORIGINS=*` para o browser o poder usar.
- A chave fica guardada só no `localStorage` do teu browser. Não a escrevas no código nem a ponhas no repositório.
- Modelos mais pequenos escrevem pior e às vezes falham o formato das respostas. Se aparecer "Falhou", tenta um modelo maior.

## Progresso

- Na versão do GitHub, tudo fica guardado no browser onde a usas. Se limpares os dados do browser, perdes o progresso.
- Para não o perder, usa **Perfil → Conta → Exportar progresso** de vez em quando e guarda o ficheiro `.json`.
- Para levar o progresso da versão no Claude: em **Perfil → Conta → Copiar progresso**, cola o conteúdo num ficheiro `plateia-progresso.json` e importa-o na versão do GitHub com **Importar**.
- Fotos ocupam espaço. O browser tem um limite de cerca de 5 MB, por isso muitas fotos podem impedir novas gravações.
