# Coffee Master

Aplicativo web de café especial: cadastro de grãos com selo de frescor,
receitas com proporção travada, preparo guiado com cronômetro por etapas,
conversão de moagem entre moedores, importação de receita por print,
comunidade com receitas públicas, diário de preparos e painel administrativo.

Versão atual do app: **v14.2** (foto da frente e do verso do pacote).

## Como o projeto é organizado

É um app estático de arquivo único, sem etapa de build:

| Arquivo | O que é |
| --- | --- |
| `index.html` | O app inteiro: telas, estilos e lógica (Firebase, Tailwind e QRCode.js via CDN). |
| `sw.js` | Service worker do PWA. O nome do cache (`CACHE_NAME`) precisa mudar a cada publicação para o celular baixar a versão nova. |
| `manifest.json` | Manifesto do PWA instalável. |
| `icon.png` | Ícone do app. |
| `.well-known/assetlinks.json` | Ligação com o app Android (TWA). |
| `backup/` | Cópia antiga do `index.html`, mantida por segurança. |
| `firestore.rules.proposta` | **Proposta** de regras do Firestore. **Não está aplicada** (ver abaixo). |

Os dados ficam no Firebase (Authentication + Firestore). Não há servidor
próprio: publicar é servir estes arquivos estáticos.

## Fluxo de trabalho (branch de teste e bancada)

1. Mudanças nascem numa branch de teste (ex.: `teste-faxina-e-torras`),
   nunca direto na `main`, que é a versão em uso.
2. A branch é testada na bancada do Command Hub
   (Coffee-Master → branch de teste → Testar), no celular.
3. Só depois do teste aprovado a branch é juntada (merge) na `main`.
4. A cada publicação, subir juntos: a versão no título do `index.html`
   (ex.: `Coffee Master v14.2`) e o `CACHE_NAME` do `sw.js`
   (ex.: `cm-v38-foto-frente-verso`).

Atenção: a bancada conversa com o banco real. Navegar e conferir telas é
seguro; cadastrar, editar ou excluir registros lá mexe nos dados de verdade.
Para testar cadastro, use um grão de teste identificável e apague depois.

## Dados do grão (coleção `cafes`)

Campos principais de cada documento:

| Campo | Conteúdo |
| --- | --- |
| `prod`, `nome` | Produtor e identificação do grão. |
| `variedade`, `processo`, `torrefacao`, `altitude` | Dados do café. |
| `torra` | `CLARA`, `MÉDIA-CLARA`, `MÉDIA`, `MÉDIA-ESCURA` ou `ESCURA`. |
| `data` | Data da torra (base do selo de frescor). |
| `aberto` | Data em que o pacote foi aberto (opcional; ideal consumir em até 30 dias). |
| `notas` | Notas sensoriais. |
| `acabou` | Se o café acabou. |
| `photo` | Foto da **frente** do pacote, em base64 (`data:image/jpeg;base64,...`). É a foto principal: aparece na lista e nos detalhes. |
| `fotoVerso` | Foto do **verso** do pacote, em base64. Opcional; aparece nos detalhes, ao lado da frente. |
| `owner_uid`, `owner_nick` | Dono do registro. |
| `visibilidade` | `privado` ou `publico` (comunidade). |
| `ts` | Data/hora da última gravação. |

Compatibilidade: grãos antigos só têm `photo` e continuam funcionando como
"só frente", sem migração. Pacote só com frente também segue igual: o campo
`fotoVerso` simplesmente fica vazio/ausente.

Outras coleções: `receitas`, `logs` (diário), `equipamentos` (moedores e
métodos) e `users` (perfil). Todas usam `owner_uid` e, quando faz sentido,
`visibilidade`.

## Fotos e o limite do Firestore

Cada documento do Firestore tem limite de ~1 MB, e as fotos vão embutidas em
base64 no próprio documento do grão. Para as duas caberem com folga, o app
reduz cada foto no aparelho antes de salvar, preservando a proporção (sem
cortar o pacote):

- **Frente:** começa em até 1024 px, mirando ~220 mil caracteres em base64
  (teto de 260 mil).
- **Verso:** começa em até 1280 px, mirando ~300 mil caracteres (teto de
  320 mil), porque o verso tem texto pequeno de rótulo para continuar legível.
- A compressão desce em etapas (qualidade JPEG, depois dimensão) até atingir
  o alvo. A soma das duas nunca passa de 600 mil caracteres (~586 KB), bem
  abaixo do limite do documento.
- Se mesmo assim a foto não couber, o app avisa e não salva aquela foto.
- Na edição, foto que não foi mexida não é regravada; frente e verso podem
  ser trocadas ou removidas de forma independente.
- Foto só é exibida se for imagem embutida válida (`fotoValida`/`imgSegura`);
  texto de usuário é sempre escapado com `escH` antes de ir para a tela.

## Regras do Firestore: proposta, não aplicada

O arquivo `firestore.rules.proposta` é uma **proposta** guardada no
repositório para revisão. Ele **não** está valendo no Firebase: a proteção
atual depende das regras configuradas no console.

Antes de aplicar qualquer regra nova:

1. Trocar o e-mail de administrador de exemplo pelo real.
2. Testar no simulador de regras do Firebase com contas de teste
   (dono, outro usuário e admin).
3. Só então colar no console, conferindo coleção por coleção.

Nunca aplicar as regras como parte de um merge de branch.
