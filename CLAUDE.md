# Instruções para o Claude

## Segurança e pentest (regra obrigatória)

O usuário pediu: **sempre lembrar de fazer pentest / revisão de segurança em todos os jogos e projetos.**
Este repositório é o site; a regra vale aqui também, adaptada para web.

- Lembrar o usuário da revisão de segurança antes de publicar mudanças no site.
- Ao começar a trabalhar em um repositório de jogo novo que ainda não tenha um `CLAUDE.md`
  com esta regra, lembrar o usuário de copiá-la para ele.
- O pentest só é feito em sistemas do próprio usuário, com autorização.

### Checklist do site

- [ ] Nenhum segredo (chave de API, token, senha) em HTML/JS: o repositório e o site são públicos.
- [ ] Scripts externos só de origens confiáveis, com versão fixa (e `integrity` quando possível).
- [ ] Links externos com `rel="noopener noreferrer"` quando abrirem em nova aba.
- [ ] Formulários ou conteúdo dinâmico: escapar entradas (evitar XSS); não usar `innerHTML` com dados externos.
- [ ] Política de privacidade (`privacidade.html`) atualizada com o que os jogos realmente coletam (LGPD).
