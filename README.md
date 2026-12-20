# Assistente de instalação do Tribo OS

A mídia de instalação busca a interface deste repositório pelo manifesto assinado
`instalador.json` no repositório `tribo-os/registro-tribo`. Cada publicação aponta
para o commit e o SHA-256 do ZIP. A mídia confirma a assinatura e a integridade
antes de servir o assistente em sua origem local.

A interface usa o contrato de API da mídia em `/api/setup`. Alterações
compatíveis podem ser publicadas sem gerar uma nova ISO.

Na versão 1.0.1, a tela de idioma informa os riscos do beta e pede
confirmação antes de avançar. O aceite vale para a página aberta e também é
pedido quando um novo navegador retoma uma instalação ainda não iniciada.
A confirmação final do plano de disco continua obrigatória.
