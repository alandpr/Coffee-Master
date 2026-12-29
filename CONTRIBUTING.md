# Como contribuir com o Coffee Master

Obrigado pelo interesse! O Coffee Master é um app de café especial feito
para uso real no celular. Toda ajuda é bem-vinda: ideia, relato de erro,
teste, texto e código.

## Pedir uma função ou reportar um erro

Abra uma [issue](https://github.com/alandpr/Coffee-Master/issues/new/choose)
e escolha o modelo:

- **Erro** — o que aconteceu, o que você esperava, em qual tela e aparelho.
- **Sugestão de função** — qual dor do preparo ela resolve e como você
  imagina usar. Função boa aqui resolve dor diária da barista, não enfeita.
- **Dúvida** — qualquer pergunta de uso.

Nunca cole senha, chave de API, e-mail de outra pessoa ou print com dado
pessoal numa issue pública. Problema de segurança segue o
[SECURITY.md](SECURITY.md).

## Contribuir com código (pull request)

1. Faça um fork e crie uma branch a partir da branch de teste vigente
   (hoje `teste-faxina-e-torras`), não direto da `main`.
2. Uma mudança por PR, pequena e explicada: o que muda, por que, e como você
   testou. Mudança visual precisa de print antes/depois.
3. Regras da casa:
   - Registro antigo continua funcionando: campo novo é opcional, sem
     migração obrigatória e sem quebrar quem já usa.
   - Texto de usuário sempre escapado antes de ir para a tela; foto só é
     exibida se for imagem embutida válida.
   - Grão/receita novo nasce privado; publicar é escolha da pessoa.
   - Diário e equipamentos são sempre do dono.
   - Nada de segredo, chave ou dado pessoal no código ou nos prints.
   - Sem biblioteca nova nem etapa de build sem combinar antes: o app é
     estático e publicado como está.
   - Se mexer no app, suba juntos a versão no título do `index.html` e o
     nome do cache no `sw.js`.
4. A manutenção revisa, testa na bancada (celular, com grão de teste) e só
   então junta na branch de teste; a `main` recebe depois do teste aprovado.

## Como o projeto é mantido

A manutenção decide ordem e momento das melhorias, implementa em branch de
teste, responde issues e PRs e publica versões com resumo no
[CHANGELOG.md](CHANGELOG.md). O projeto é distribuído sob a
[licença MIT](LICENSE); ao contribuir, você concorda que sua contribuição
seja distribuída sob a mesma licença. Decisões de custo e visibilidade do
repositório são do autor do projeto.

## Convivência

Seja gentil e direto, como numa mesa de cupping: critique a xícara, não a
pessoa. Veja o [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
