# conta

Página estática que recebe os links de email do aplicativo **Suporte** (confirmação de cadastro e
recuperação de senha) e leva a pessoa ao lugar certo:

- **No celular:** abre o aplicativo.
- **No computador:** permite concluir a redefinição de senha ali mesmo.

Publicada em https://eduardotupinamba2006-tech.github.io/conta/

## Por que este repositório é público

O GitHub Pages, no plano gratuito, só publica a partir de repositórios públicos. O código-fonte
do aplicativo continua em repositório privado — aqui está apenas esta página.

## Sobre a chave que aparece no HTML

O arquivo contém a **chave anônima** (`anon key`) do Supabase. Isso é intencional e correto: essa
chave é publicável por natureza e já viaja dentro do aplicativo instalado em cada celular. Ela
sozinha não dá acesso a dado nenhum — o que autoriza qualquer ação é o token temporário que vem
no link do email, e esse token nunca chega a este servidor, porque viaja no fragmento da URL
(depois do `#`), que os navegadores não enviam ao servidor.

Nenhuma senha, chave de serviço (`service_role`) ou credencial administrativa está aqui.

## Manutenção

O original é versionado junto do aplicativo, em `web-bridge/` no repositório do projeto. Ao
alterar lá, copiar para cá — os dois precisam ser mantidos iguais.
