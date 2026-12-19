# Assistente de instalação do Tribo OS

A mídia de instalação busca a interface deste repositório pelo manifesto assinado
`instalador.json` no repositório `tribo-os/registro-tribo`. Cada publicação aponta
para o commit e o SHA-256 do ZIP. A mídia confirma a assinatura e a integridade
antes de servir o assistente em sua origem local.

A interface usa o contrato de API da mídia em `/api/setup`. Alterações
compatíveis podem ser publicadas sem gerar uma nova ISO.
