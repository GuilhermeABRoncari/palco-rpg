# Arquitetura inicial — proposta técnica

## Execução
Controlador Android no tablet e receptor Android no projetor, conectados à mesma rede local. O receptor hospeda um serviço local durante a apresentação; o controlador inicia a conexão. Endereço manual/QR primeiro; descoberta automática depois. Não requer saída de vídeo USB-C nem espelhamento.

Kotlin é a linguagem proposta. Bibliotecas, versões do SDK e codecs só serão fixados quando a configuração de compilação for instalada e verificada. Não existe dependência Android configurada nesta revisão.

## Separação de dados
O tablet mantém biblioteca, notas privadas, cena em preparação e projeto completo. O receptor recebe apenas um snapshot de apresentação e os arquivos referenciados por ele. O exportador usa lista explícita de campos públicos; nunca serializa o projeto privado inteiro.

## Rede e pareamento
Proposta: conexão persistente para comandos e transferência de arquivos pela rede local. Pareamento explícito com código temporário mostrado no projetor; credenciais de sessão fora dos arquivos de campanha. O desenho de autenticação e transporte ainda precisa ser implementado e testado. Rede local não equivale a autorização automática.

Um mestre por receptor no primeiro marco. Rejeitar comandos de clientes não pareados. Disponibilizar encerramento de sessão e limpeza de pareamento.

## Preparar e apresentar
1. Tablet solicita preparação de snapshot identificado por revisão.
2. Receptor enumera recursos ausentes.
3. Recursos são transferidos com tamanho e hash verificados, sem usar nomes de arquivo como caminhos arbitrários.
4. Receptor responde pronto somente após validar e carregar os recursos.
5. Ao tocar Apresentar, o tablet envia o identificador preparado.
6. Receptor troca atomicamente a cena e confirma a revisão exibida.

Falha de preparação mantém a cena anterior. Um comando antigo não substitui uma revisão nova. Tentativas repetidas devem ser idempotentes por requestId. Uma alteração em rascunho nunca afeta a projeção.

## Renderização
Camadas com identificador, ordem, visibilidade, posição normalizada, tamanho e opacidade. Uma imagem de fundo e um personagem PNG primeiro; vídeo em loop depois. Ajuste de proporção preserva geometria com barras quando necessário. Pré-carregamento dentro de um orçamento de memória e cache com limite configurável; não armazenar toda a biblioteca no projetor.

Começar a validação em 720p. Transparência de vídeo depende dos codecs do receptor e precisa de teste real. PNG transparente é o caminho inicial. Arte animada não é gerada pelo aplicativo.

## Recuperação
Ao perder o controlador, manter a cena corrente e seus recursos locais. Ao reconectar, consultar estado público e revisão exibida. Reinício do receptor deve começar numa tela neutra, sem apresentar conteúdo antigo automaticamente. Escurecer a projeção é comando separado do rascunho.

## Áudio
Aplicação visual silenciosa por padrão, inclusive vídeos importados. Bardo permanece independente no celular. Integração futura exige contrato acordado com seu autor.
