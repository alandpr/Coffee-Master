# Privacidade do Coffee Master — rascunho

> **Rascunho para revisão antes de ampliar o convite à comunidade.**
> Este texto descreve, em linguagem simples, o que o app guarda hoje e o que
> é público ou privado. Ele ainda não é uma política de privacidade final
> nem um termo de uso.

## O que o app guarda

- **Conta:** nickname, e-mail, tipo de perfil (pessoal ou comunidade) e o
  identificador da conta, no Firebase Authentication e no Firestore. A senha
  é cuidada pelo Firebase; o app não a guarda.
- **Grãos:** dados do café, datas, notas, fotos frente/verso e, se você
  preencher, peso, estoque restante e preço pago.
- **Receitas:** método, dose, água, proporção, temperatura, moagem, etapas
  e observações.
- **Diário:** preparos, notas, escalas sensoriais, resultado da xícara,
  tags de sabor e observações.
- **Equipamentos:** seus moedores e métodos.
- **No aparelho:** tema, som e, se você salvar, sua chave do Gemini. A chave
  fica no navegador do aparelho e só é enviada ao Google quando você pede a
  leitura de um print com ela.

## O que é privado e o que é público

- Grão e receita novos **nascem privados**. Só aparecem para outros usuários
  se você marcar **Comunidade** naquele item; dá para voltar a privado
  editando o item.
- Num grão público, outros usuários veem os dados do café, notas, datas,
  fotos frente/verso e seu nickname. Estoque e preço não aparecem na tela
  deles.
- Numa receita pública, outros usuários veem a receita e seu nickname, e
  podem preparar e compartilhar.
- **Diário e equipamentos são sempre só seus.**
- Seu e-mail não é mostrado para outros usuários no app.
- A administração do projeto consegue ver contas e conteúdos para suporte e
  moderação.

## Compartilhamento por link, QR e imagem

Ao compartilhar uma receita, o link e o cartão contêm os dados daquela
receita e seu nickname. Quem receber pode importar e salvar uma cópia.
Compartilhe só o que você quer que circule.

## Leitura de print

Com a chave do Gemini, o print escolhido é enviado ao Google para leitura.
Sem a chave, a leitura é feita no próprio aparelho. Confira sempre os
números antes de salvar.

## Exclusão

Você pode excluir seus grãos, receitas e registros do diário dentro do app.
A exclusão completa da conta e de todos os dados ainda não é automática:
será tratada antes da abertura ampla à comunidade, com caminho claro para
pedir e confirmar a exclusão.

## Regras de proteção do banco (aplicadas)

Desde 2027-01-01 valem as regras do arquivo `firestore.rules`, aplicadas
no projeto depois de validadas em simulador com contas de teste
(visitante, dono, outro usuário e administração):

- Sem login, não se lê nem grava nada.
- **Diário, equipamentos e perfil são só do dono** — e da administração do
  projeto, para suporte e moderação. Outro usuário não lê seu perfil (que
  guarda seu e-mail); seu nickname aparece gravado nos itens que você
  publica.
- Grão/receita de outra pessoa só pode ser **lido** se estiver marcado
  como comunidade (público); editar e excluir é só do dono (ou da
  administração). Item sem marcação de visibilidade é tratado como
  privado.
- Ninguém troca o dono de um item numa edição.

## Antes de convidar o público (pendências)

- [x] Aplicar as regras de proteção do Firestore depois de testar no
      simulador com contas de teste. *(feito em 2027-01-01)*
- [ ] Separar campos sensíveis do grão público (estoque/preço) para não
      viajarem no mesmo documento público.
- [ ] Denúncia, bloqueio e moderação de conteúdo da comunidade.
- [ ] Exclusão completa de conta e dados, com confirmação.
- [ ] Revisar este rascunho e publicar privacidade e termos finais.
