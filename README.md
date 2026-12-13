# Minhas Métricas

Aplicativo estático e responsivo para prospecção e organização de contatos.

## Publicação no GitHub Pages
1. Abra **Settings** do repositório.
2. Entre em **Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch `main` e a pasta `/(root)`, depois salve.

## Funcionalidades
- Cadastro de interessados com nome do custodiado, CPF, contato, parentesco, telefone, observações e status.
- Lista local com pesquisa e filtro por status.
- Edição e exclusão individual ou total.
- Compartilhamento do registro pelo menu nativo do aparelho; em navegadores sem esse recurso, usa WhatsApp Click to Chat.
- Interface responsiva para celular e computador.

## Armazenamento e privacidade
- O aplicativo usa **IndexedDB** do navegador para manter os cadastros no aparelho e perfil de navegador em que foram criados.
- Não existe backend, planilha, sincronização, conta de usuário ou envio automático dos cadastros ao GitHub.
- Os dados não aparecem automaticamente em outro celular ou computador.
- Apagar os dados do site/navegador, trocar de perfil, usar navegação privada ou perder o aparelho pode apagar ou tornar os registros inacessíveis.
- IndexedDB não é um cofre criptografado. Qualquer pessoa com acesso ao aparelho e ao perfil do navegador pode potencialmente acessar os registros.
- Não armazene dados além do necessário. Proteja o aparelho com senha/biometria e não compartilhe o perfil do navegador.
- O conteúdo enviado ao WhatsApp passa a ser tratado pelo aplicativo e pelo destinatário. O site não consegue apagar mensagens já enviadas.

O repositório contém apenas o código do aplicativo. **Nunca inclua cadastros reais, CPFs, telefones ou informações de clientes em arquivos ou commits do GitHub.**
