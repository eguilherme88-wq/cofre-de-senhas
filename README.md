# Cofre de senhas

Gerenciador de senhas em uma única página HTML, sem servidor e sem dependências. Os dados ficam criptografados no `localStorage` do navegador.

## Recursos

- Criptografia AES-256-GCM com chave derivada por PBKDF2-SHA-256 (310.000 iterações)
- Senha mestra com bloqueio automático após 5 minutos de inatividade
- Cadastro de sistemas com categoria, URL, usuário, senha e observações
- Busca e filtro por categoria, agrupamento por categoria
- Gerador de senhas e medidor de força
- Cópia com limpeza automática da área de transferência após 30 s
- Backup e restauração (o backup continua criptografado)
- Tema claro e escuro (segue o sistema por padrão, com alternância manual salva)
- Modo tela cheia
- Atalhos: `/` para buscar, `Ctrl/Cmd + L` para bloquear

## Uso

Abra o `index.html` em um navegador atualizado, ou publique com GitHub Pages.

> Os dados ficam só no navegador em que o cofre foi criado. Faça backups periodicamente. A senha mestra não pode ser recuperada.
