# Segurança

## Reportar um problema de segurança

Se você encontrar uma falha que exponha dados de usuários, permita editar ou
apagar o conteúdo de outra pessoa, ou contorne o login:

1. **Não** abra issue pública com detalhes nem com dados de ninguém.
2. Não acesse, baixe nem altere dados de outras pessoas para “provar” a
   falha. Pare no mínimo necessário para descrever o problema.
3. Avise a manutenção pelo canal privado disponível no perfil do projeto no
   GitHub, descrevendo a tela, o passo a passo e o impacto, sem colar senha,
   chave ou dado pessoal.

A manutenção confirma o recebimento, corrige em branch de teste e só divulga
detalhes depois da correção publicada.

## O que já é feito

- Login e senha pelo Firebase Authentication.
- Grão/receita novo nasce privado; comunidade é escolha por item.
- Diário e equipamentos são sempre do dono.
- Texto de usuário é escapado antes de aparecer na tela; foto só é exibida
  se for imagem embutida válida.
- A chave opcional do Gemini fica só no aparelho da pessoa.
- As regras de proteção do Firestore (`firestore.rules`) foram aplicadas
  em 2027-01-01, depois de validadas em simulador: nada para quem não está
  logado; diário, equipamentos e perfil só do dono (e da administração);
  item de outra pessoa só é lido se estiver público, e só o dono edita ou
  exclui.

## Fora de escopo

Ataques de negação de serviço, spam de cadastro sem impacto em dados e
relatos gerados só por scanner automático, sem demonstração no app.
