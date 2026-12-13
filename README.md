# Minhas Métricas

Formulário estático e responsivo para organizar informações temporárias e compartilhá-las pelo WhatsApp.

## Publicação
O projeto pode ser publicado pelo GitHub Pages:
1. Abra **Settings** do repositório.
2. Entre em **Pages**.
3. Em **Build and deployment**, selecione **Deploy from a branch**.
4. Escolha a branch `main` e a pasta `/(root)`, depois salve.

## Privacidade e funcionamento
- Não há backend, banco de dados ou integração com planilhas.
- O código não usa localStorage, sessionStorage, cookies, analytics ou scripts externos.
- Os campos ficam somente na memória da página enquanto ela está aberta.
- O botão Compartilhar usa a janela nativa do dispositivo (`navigator.share`) quando disponível.
- Em navegadores sem compartilhamento nativo, abre o WhatsApp Click to Chat com o texto preenchido. Nesse fallback, o texto é incluído na URL enviada ao WhatsApp.
- O usuário escolhe o contato e confirma o envio no WhatsApp.
- O formulário não é apagado automaticamente após compartilhar. O usuário deve usar **Limpar formulário** quando terminar.

**Atenção:** não é possível garantir apagamento de capturas de tela, histórico do navegador, memória do sistema operacional, dados do aplicativo de compartilhamento ou mensagens já enviadas. Evite inserir dados além do necessário e use o site somente em dispositivo confiável.
