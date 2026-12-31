# Samuel Carvalho

Ciência da Computação, UNIFEOB

**Linguagens:** Python, C, C++, Dart e SQL

**Ferramentas e assuntos:** Power BI, MySQL, IA local (Ollama e Gemma), RAG, embeddings, bancos vetoriais (ChromaDB), engenharia de prompt, agentes com MCP, n8n, Claude Code, redes, Internet das Coisas (IoT), Git e GitHub

## Projetos

### [AI Sniffer](https://github.com/samuel-carvalho-dev/AI-Sniffer)

Monitor de rede com IA local. Captura o tráfego, identifica qual programa está falando com quem, aplica regras de segurança e gera um relatório visual com o que fazer. A análise é explicada por um modelo que roda no próprio PC, sem enviar dados para a nuvem.

- **8 verificações:** varredura de rede e de portas, ARP spoofing, aparelhos desconhecidos, DNS suspeito, dados sem criptografia, envios grandes e portas incomuns
- **IA com limites:** o Python decide os alertas e a IA só explica; a resposta é conferida antes de entrar no relatório
- **Qualidade:** testes automatizados e modo demonstração com tráfego inventado
- **Feito com:** Python, Scapy, psutil e Ollama (Gemma)
- **O que apliquei:** análise de tráfego com Scapy e Wireshark (ARP, DNS, TCP/UDP), integração de um LLM local em Python e engenharia de prompt para reduzir alucinações, separando a detecção por regras da explicação pela IA

Comecei escrevendo a primeira versão enquanto aprendia Python e integração com LLM local e evoluí o projeto com o Claude.

### [Assistente de IA com notas do Obsidian](https://github.com/samuel-carvalho-dev/ia-memoria-obsidian)

Responde perguntas usando as minhas anotações e mostra de qual nota tirou a resposta. A IA roda no próprio computador, sem enviar as notas para a nuvem.

- **Feito com:** Python, ChromaDB e Ollama
- **O que apliquei:** RAG, busca por significado, bancos vetoriais e execução de um modelo de IA local

### [EasyAir](https://github.com/samuel-carvalho-dev/Projeto-EasyAir)

Controla o ar-condicionado de uma sala por aplicativo. Também liga sozinho quando há gente e está quente, e desliga depois de 5 minutos sem movimento.

- **Feito com:** ESP32, C++, MQTT, React e TypeScript
- **O que apliquei:** leitura de sensores, comunicação entre placa e aplicativo por MQTT e envio de sinais infravermelhos

### AgroGestor

Sistema de controle de insumos agrícolas, feito em equipe de 6 pessoas para uma propriedade rural em atividade e a partir de entrevista com o produtor. Foi pensado para substituir a ficha de papel: registra cada aplicação, converte as doses, controla compras e estoque e mostra onde há desperdício.

O projeto tem três partes ligadas entre si:

- **Aplicação em Dart:** aplica as regras da fazenda, recusa dados inválidos e tem mais de 700 testes automatizados.
- **Banco MySQL, em que também atuei:** 11 tabelas e 14 gatilhos de auditoria, que registram o que foi alterado, por quem e quando.
- **Painel no Power BI, feito por mim:** 6 páginas com filtros, cada uma feita para responder a uma pergunta do produtor.

| Página do painel | Pergunta que responde |
|---|---|
| Visão geral | Como está a safra até agora? |
| Insumos | Quais produtos são mais usados e quais mais se perdem? |
| Desperdício | Onde e por que há desperdício, e quanto ele custa? |
| Aplicadores e operação | Quem aplica, como e com que desvio da dose prevista? |
| Compras e estoque | As compras acompanham o uso? O estoque cobre o que está programado? |
| Calendário e sazonalidade | Quando se aplica e quando é preciso refazer por causa do clima? |

- **Feito com:** Power BI, MySQL e Dart
- **O que apliquei:** transformação de perguntas do cliente em indicadores, comparação entre previsto e realizado, cálculo de custo de desperdício e de estoque teórico, e trabalho em equipe pelo GitHub

Os dados da propriedade são confidenciais, por isso não há imagens do painel aqui.
