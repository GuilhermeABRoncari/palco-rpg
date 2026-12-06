# Palco RPG

Palco visual local para mesas presenciais: o mestre prepara e controla cenas em um tablet Android; um receptor Android no projetor apresenta ambientes e personagens aos jogadores. O áudio é operado separadamente, com possibilidade de integração futura com o Bardo.

**Estado: fundação do projeto. Não há APK, transmissão ou renderizador funcional nesta revisão.**

## Objetivo
- Funcionar durante as sessões sem PC, internet, assinatura ou conta externa.
- Usar a rede Wi-Fi local para transferir recursos e comandos.
- Manter prévia e notas privadas no tablet.
- Exibir fundos estáticos/animados e personagens em camadas independentes.
- Preparar a próxima cena antes de apresentá-la.
- Salvar projetos localmente e permitir backup/exportação.

## Estrutura
- `apps/controller/`: escopo do controlador Android.
- `apps/receiver/`: escopo do receptor Android.
- `protocol/`: contrato inicial de comunicação e exemplos públicos sintéticos.
- `docs/`: arquitetura, marcos e validação nos aparelhos.

Leia [a arquitetura](docs/architecture.md) e [o roteiro de desenvolvimento](docs/roadmap.md).

## Primeiro marco
Conectar os aparelhos, apresentar uma imagem, mostrar/esconder um personagem e escurecer a projeção. Só depois adicionar vídeo e editor de cenas.

A implementação Android e a configuração de compilação serão introduzidas no marco de conectividade. O suporte efetivo a instalação, reprodução e rede deve ser validado nos dispositivos físicos.

## Conteúdo e privacidade
Este repositório contém apenas o aplicativo e exemplos genéricos. Campanhas, notas de mestre, artes, livros, backups e recursos privados ficam fora do repositório. Projetos reais não devem ser usados como fixtures.

## Licença
MIT. Recursos de terceiros mantêm suas próprias licenças e não estão incluídos.
