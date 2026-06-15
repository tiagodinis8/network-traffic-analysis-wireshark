 Análise de Tráfego de Rede com Wireshark

 Objetivo

Este projeto teve como objetivo analisar tráfego de rede real através do Wireshark, identificando protocolos, comunicações cliente-servidor e padrões básicos relevantes para redes e cibersegurança.

O foco principal foi compreender melhor o funcionamento de protocolos como DNS, TCP, TLS/HTTPS e HTTP, bem como desenvolver competências práticas de análise de pacotes, úteis em contextos de SOC, Blue Team e suporte de redes.

 Ferramentas utilizadas

 Wireshark
 Browser
 Terminal/CMD
 Sistema operativo Windows/Linux
 Git/GitHub para documentação

 Metodologia

Foi realizada uma captura de tráfego numa interface de rede local durante a navegação em websites públicos. Após a captura, foram aplicados filtros no Wireshark para isolar diferentes tipos de tráfego e analisar o comportamento da comunicação.

Filtros utilizados:

dns
tcp
tls
http
ip.addr == [IP_LOCAL]

 Análise realizada

 1. Análise de DNS

Foram identificados pedidos DNS realizados pelo sistema para resolver nomes de domínio em endereços IP. Esta etapa permitiu observar como o computador consulta servidores DNS antes de estabelecer ligação a serviços externos.

Aspetos observados:

 domínio consultado;
 servidor DNS utilizado;
 resposta recebida;
 endereço IP associado ao domínio.

 2. Análise de TCP

Foi analisado o processo de estabelecimento de ligação TCP entre o cliente e servidores externos.

Aspetos observados:

 SYN;
 SYN/ACK;
 ACK;
 portas de origem e destino;
 endereço IP local e remoto.

Esta análise ajudou a compreender o processo de criação de uma sessão de comunicação entre dois sistemas.

 3. Análise de TLS/HTTPS

Foi observado tráfego TLS associado à navegação em websites HTTPS. Apesar do conteúdo estar cifrado, foi possível identificar metadados importantes, como IPs de destino, portas utilizadas e estabelecimento da sessão segura.

Aspetos observados:

 utilização da porta 443;
 tráfego cifrado;
 diferença entre conteúdo visível e conteúdo protegido por TLS.

 4. Estatísticas de comunicação

Foram usadas funcionalidades do Wireshark, como “Statistics > Conversations”, para identificar comunicações entre o computador local e diferentes endereços externos.

Esta análise permitiu perceber que sistemas comunicaram entre si, que protocolos foram usados e qual o volume de tráfego gerado.

 Conclusões

Este projeto permitiu consolidar conhecimentos fundamentais de redes e cibersegurança, nomeadamente na análise de pacotes, identificação de protocolos e interpretação de comunicações cliente-servidor.

Através do Wireshark, foi possível perceber melhor como funcionam processos essenciais como resolução DNS, estabelecimento de ligações TCP e comunicações HTTPS.

Este tipo de análise é relevante para funções de SOC, Blue Team, suporte de redes e cibersegurança, onde a capacidade de interpretar tráfego de rede é importante para investigar eventos, identificar comportamentos anómalos e compreender comunicações entre sistemas.

 Próximos passos

 Analisar tráfego gerado por comandos como `ping`, `tracert` e `nslookup`.
 Comparar tráfego HTTP e HTTPS.
 Estudar exemplos de tráfego suspeito.
 Criar regras simples de deteção baseadas em padrões de rede.

