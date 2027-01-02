# Changelog

Todas as mudanças relevantes do Coffee Master, em linguagem simples.
Versões marcadas como **em teste** ainda não entraram na `main` (versão em
uso): elas aguardam teste no celular e aprovação.

## Depois da v14.4 — 2027-01-01

- Regras de proteção do Firestore aplicadas no projeto, depois de
  validadas em simulador (visitante, dono, outro usuário e administração):
  sem login não se lê nada; diário, equipamentos e perfil só do dono (e da
  administração, para suporte); grão/receita alheio só é lido se estiver
  público. O arquivo aplicado é o `firestore.rules` da raiz do repo; a
  antiga proposta foi removida.
- Vitrine: telas reais do app no README (com dados de exemplo), selos e
  tarefas para iniciantes.

## v14.4 — lançada em 2026-12-29

Lançamento aprovado pelo Alan, reunindo também a v14.2, a v14.3 e as
melhorias anteriores da mesma branch de teste.

- Visibilidade por item: grão e receita novos nascem privados; publicar na
  comunidade é escolha no cadastro, com selo 🔒/🌎 nas listas e detalhes.
- Cadastro novo começa como pessoal (privado), com explicação da diferença.
- “Esqueci minha senha” na tela de entrada e validação do cadastro.
- Proteções: só o dono (ou o admin) edita/exclui grão, receita e registro;
  painel admin conferido também nas funções internas; excluir perfil no
  admin agora diz a verdade (não apaga conta nem dados).
- Vitrine do GitHub: README público, guias de contribuição, segurança e
  convivência, modelos de issue/PR, rascunho de privacidade e ilustrações.
- Licença MIT adotada para o código, com o texto completo no arquivo
  `LICENSE`.

## v14.3 — incluída no lançamento da v14.4

- Diário da barista: resultado da xícara (ácida, amarga, aguada, forte,
  equilibrada) com ajuste sugerido para a próxima extração, mostrado nos
  detalhes do grão e na tela de preparo.
- Estoque e custo do grão: peso, restante, doses estimadas, aviso de
  acabando, custo por dose/kg e baixa da dose ao salvar o preparo.
- Receita campeã por grão com “Preparar de novo” preenchido.
- Tags de sabor de um toque e resumo sensorial nos detalhes.
- Admin consegue abrir para editar grão/receita fora da lista carregada.

## v14.2 — incluída no lançamento da v14.4

- Foto da frente e do verso do pacote, independentes e opcionais; grão
  antigo com uma foto aparece como frente, sem migração.
- Compressão adaptativa das fotos para caber no documento do banco, com o
  verso maior para o texto do rótulo continuar legível.
- README do projeto e cache do PWA atualizado.

## Antes da v14.2 — incluído no lançamento da v14.4

- Torras intermediárias média-clara e média-escura.
- Faxina de segurança: texto de usuário escapado nas telas da comunidade,
  admin, diário e seletores; foto só exibida se for imagem embutida válida.
- Sugestões de barista: escala visual de torra, janela ideal por torra,
  dicas de temperatura/moagem/proporção e campo “Aberto em”.
- Proposta de regras do Firestore guardada no repo, ainda não aplicada
  na época (substituída pelas regras aplicadas em 2027-01-01).

## v14.1 — versão anterior na `main`

- Grãos com selo de frescor, receitas com proporção travada, preparo guiado
  com cronômetro por etapas e conversão de moagem entre moedores.
- Importar receita por print (Gemini com chave da própria pessoa ou OCR
  gratuito no aparelho), compartilhar por imagem, link e QR.
- Contas com perfil pessoal/comunidade, receitas públicas, diário de
  preparos, painel administrativo e apoio via Pix.
- Temas claro e escuro; PWA instalável.
