# Página de apresentação do GitHub

## Problema

Os cartões de estatísticas do README apontavam para `github-readme-stats.vercel.app`. Esse deploy público está pausado e responde `503 DEPLOYMENT_PAUSED`. O README local estava íntegro; o serviço externo é que saiu do ar.

O parâmetro `count_private=true` da URL antiga não tinha efeito, porque a instância pública não lia repositórios privados. Os cartões novos usam só dados públicos.

## Decisão

Gerar os SVGs dentro deste repositório, num workflow agendado, e versioná-los em `profile/`. O README deixa de depender de um servidor de terceiro para os cartões e para a cobrinha.

A página fica nesta ordem:

1. Apresentação e contato profissional (LinkedIn e e-mail).
2. Stack, com os mesmos ícones de antes e URLs do Devicon fixadas em `v2.18.0`.
3. Estatísticas (`profile/stats.svg` e `profile/top-langs.svg`).
4. YouTube, Instagram, Twitch e a cobrinha (`profile/snake.svg`).

Não há seção de projetos em destaque. Os pins continuam na interface do GitHub.

## Passos

1. Trabalhar na branch `feat/profile-readme`, sem commit direto na `main`.
2. Trocar o README e aposentar `.github/workflows/cobrinha.yml`.
3. Publicar a branch e revisar o Markdown em `blob/feat/profile-readme/README.md`. O perfil público continua na `main`.
4. Rodar o workflow manualmente nessa branch para gravar os três SVGs.
5. Merge só depois da revisão. A volta, se precisar, é apagar a branch ou reverter o merge.

## Pontos positivos

- Os cartões continuam aparecendo mesmo se o host público antigo seguir pausado.
- Um workflow só atualiza estatísticas e cobrinha, no lugar de dois mecanismos.
- As actions estão presas em tags de release (`v2.1.1`, `v3.5.0`, `v7.0.1`).
- Ícones de Docker e Livewire deixam de apontar para páginas HTML do GitHub.

## Pontos negativos

- Os números atualizam uma vez por dia, não a cada visita.
- Commits privados não entram na conta sem um token pessoal com acesso a eles.
- O primeiro carregamento completo só existe depois que o workflow grava os SVGs.
- Em alguns repositórios de perfil, o `GITHUB_TOKEN` recebe 403 ao fazer push. Nesse caso o checkout precisa de um PAT em secret, criado pelo dono do repositório.
