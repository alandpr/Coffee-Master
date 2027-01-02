<p align="center"><img src="icon.png" alt="Ícone do Coffee Master" width="96"></p>

# Coffee Master

<p align="center">
  <a href="https://github.com/alandpr/Coffee-Master/releases"><img alt="Versão" src="https://img.shields.io/github/v/release/alandpr/Coffee-Master?label=vers%C3%A3o&color=6f4e37"></a>
  <a href="LICENSE"><img alt="Licença MIT" src="https://img.shields.io/github/license/alandpr/Coffee-Master?color=6f4e37"></a>
  <a href="https://alandpr.github.io/Coffee-Master/"><img alt="Abrir o app (PWA)" src="https://img.shields.io/badge/app-PWA%20gratuito-6f4e37"></a>
</p>

**Seu caderno de barista para café especial — do pacote à xícara perfeita.**

O Coffee Master ajuda quem prepara café especial em casa a cadastrar grãos,
acompanhar o frescor, montar receitas, preparar com cronômetro guiado e
aprender com cada xícara: o app lembra como ficou e sugere o ajuste da
próxima extração.

> **Estado atual:** projeto em evolução ativa. A versão em uso é a da branch
> `main`; novidades são testadas antes numa branch de teste e só entram depois
> de conferidas no celular. Veja o [CHANGELOG](CHANGELOG.md).

## Usar o app

Abra o Coffee Master no navegador do celular:

**https://alandpr.github.io/Coffee-Master/**

Não precisa baixar nada de loja de aplicativos. Para deixar como app na tela
inicial (PWA):

- **Android (Chrome):** abra o link → menu ⋮ → **Instalar app** ou
  **Adicionar à tela inicial**.
- **iPhone (Safari):** abra o link → botão Compartilhar →
  **Adicionar à Tela de Início**.

Requisitos: um navegador atual e internet para entrar na conta e sincronizar
os dados. Crie sua conta com e-mail e senha na primeira abertura.

## O que ele faz

- **Grãos** — produtor, variedade, processo, torrefação, altitude, nível de
  torra (da clara à escura, com os níveis intermediários), data da torra,
  data de abertura, notas sensoriais e **foto da frente e do verso** do pacote.
- **Selo de frescor** — janela ideal de consumo calculada pela torra e pela
  data, com aviso para consumir em até 30 dias depois de abrir.
- **Estoque e custo** — peso do pacote, quanto resta, doses estimadas, aviso
  de “acabando”, custo aproximado por dose e por kg, com baixa da dose ao
  salvar um preparo (opcional).
- **Receitas** — método, dose, água, proporção travada, temperatura, moagem
  de referência e despejos por etapas (bloom + ataques).
- **Preparo guiado** — cronômetro por etapas com alvo em gramas, som, voz,
  vibração, tela acesa e drenagem adicional; dicas de temperatura, moagem e
  proporção conforme a torra.
- **Equipamentos** — seus moedores e métodos, catálogo de moedores populares
  e conversão de cliques entre moedores (estimativa, ajuste pelo sabor).
- **Diário da barista** — nota, escalas sensoriais, resultado da xícara
  (ácida, amarga, aguada, forte ou equilibrada), tags de sabor e o ajuste
  sugerido para a próxima vez, que volta na tela de preparo.
- **Receita campeã** — marque o preparo perfeito de cada grão e use
  “Preparar de novo” com tudo preenchido.
- **Compartilhar e importar** — cartão da receita em imagem, link/QR e
  leitura de print de receita de outro app (com chave opcional do Gemini da
  própria pessoa ou leitura gratuita no aparelho; sempre confira os números).
- **Temas claro e escuro**, apoio ao projeto via Pix dentro do app.

## Privado × comunidade

Você escolhe, item a item:

| | 🔒 Privado | 🌎 Comunidade |
| --- | --- | --- |
| Grãos | Só você vê | Outros usuários veem os dados do café, notas e fotos frente/verso |
| Receitas | Só você vê | Outros usuários veem e podem preparar e compartilhar |
| Diário de preparos | Sempre só seu | Sempre só seu |
| Equipamentos | Sempre só seus | Sempre só seus |
| Estoque e preço | Só você | Não aparecem na tela dos outros |

Grão e receita novos **nascem privados**; publicar na comunidade é uma escolha
consciente no cadastro de cada item, e dá para mudar depois editando o item.
Ao publicar, evite foto ou nota com informação pessoal. Detalhes em
[docs/privacidade.md](docs/privacidade.md) (rascunho em revisão).

## Telas

Telas reais do app, capturadas com dados de exemplo (nenhum dado de
usuário real):

| Grãos e frescor | Ficha do grão (frente e verso) |
| --- | --- |
| ![Tela real de grãos com selo de frescor](docs/screenshots/graos.svg) | ![Tela real da ficha do grão com foto frente e verso](docs/screenshots/ficha-grao.svg) |
| **Preparo guiado** | **Diário e ajuste** |
| ![Tela real do preparo guiado](docs/screenshots/preparo.svg) | ![Tela real do diário com resultado da xícara](docs/screenshots/diario.svg) |

## Pedir função, reportar erro, contribuir

- Achou um erro ou tem uma ideia? Abra uma
  [issue](https://github.com/alandpr/Coffee-Master/issues/new/choose) usando
  os modelos de erro, sugestão ou dúvida.
- Quer contribuir com código? Leia o [CONTRIBUTING.md](CONTRIBUTING.md):
  mudanças nascem em branch de teste, nunca direto na `main`.
  Começando agora? Veja as [tarefas para iniciantes](https://github.com/alandpr/Coffee-Master/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22).
- Problema de segurança? Veja o [SECURITY.md](SECURITY.md) e não exponha
  dados de ninguém na issue pública.
- Convivência: [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## Versões

Resumo no [CHANGELOG.md](CHANGELOG.md). Versão atual: **v14.4**, lançada
em 2026-12-29 (vitrine pública, visibilidade por item e proteções de
privacidade, reunindo também as fotos frente/verso e o diário da barista).

## Tecnologia

App web estático e instalável (PWA), sem etapa de build:

| Arquivo | O que é |
| --- | --- |
| `index.html` | O app: telas, estilos e lógica. |
| `sw.js` | Service worker do PWA (cache versionado a cada publicação). |
| `manifest.json` | Manifesto do app instalável. |
| `icon.png` | Ícone do app. |
| `firestore.rules` | Regras de proteção do banco (Firestore), **aplicadas em 2027-01-01** depois de validadas em simulador. |

Dados e login ficam no Firebase (Authentication + Firestore). Não há
servidor próprio. Bibliotecas via CDN: Tailwind, Firebase e QRCode.js.

## Privacidade e segurança, em linguagem simples

- Sua senha é cuidada pelo Firebase Authentication; o app não guarda sua senha.
- Diário e equipamentos são só seus. Grão/receita só aparecem para outros
  usuários se você marcar como comunidade.
- A chave opcional do Gemini fica só no seu aparelho e só é usada para ler o
  print que você escolher enviar.
- As regras de proteção do banco (`firestore.rules`) foram aplicadas em
  2027-01-01, depois de validadas em simulador: sem login não se lê nada;
  diário, equipamentos e perfil são só do dono (e da administração, para
  suporte); grão/receita de outra pessoa só é lido se estiver marcado como
  comunidade (público). Detalhes em
  [docs/privacidade.md](docs/privacidade.md).

## Licença

O Coffee Master é distribuído sob a [licença MIT](LICENSE): você pode usar,
copiar, modificar e redistribuir o código, mantendo o aviso de copyright e o
texto da licença. A licença cobre o código; o nome e a identidade do Coffee
Master não são cedidos por ela.

## Apoio

Se o Coffee Master melhorar seu café, você pode apoiar o projeto pelo Pix
dentro do app (menu de apoio). Obrigado! ☕
