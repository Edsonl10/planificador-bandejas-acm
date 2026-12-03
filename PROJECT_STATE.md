# PROJECT_STATE

Atualizado em 03/12/2026.

## Estado atual
- Produção: planificador ACM/metalon estático em Docker/Nginx no NAS, porta 8088. O ajuste das travessas laterais do commit `bb0dae2` está ativo em `http://192.168.1.36:8088/`. A imagem `planificador-bandejas-acm-planificador-acm:latest` (ID `8fe7664fd50a`) foi construída do mesmo commit e verificada pelo auxiliar `acm-build-travessas-20261109`, que terminou sem porta publicada. O contêiner de produção segue em execução com o HTML atualizado.
- Fonte no NAS: `/share/CACHEDEV1_DATA/docker/planificador-bandejas-acm`. A alteração local anterior do HTML foi preservada no stash `antes-led-20261023`; conteúdo já incorporado à versão no GitHub.
- Para futuras atualizações: verificar primeiro o estado da cópia no NAS; usar `git pull` e `docker compose up -d --build` nessa pasta, preservando alterações locais. Não reutilizar a imagem antiga de setembro. A última sincronização confirmada da cópia local no NAS foi no commit `5f57d123`. A imagem de 09/11 foi construída do arquivo compactado do GitHub; sincronizar o checkout antes de reconstruir a partir da pasta local.
- GitHub é a fonte de verdade. Ler `AGENTS.md` e este arquivo antes de alterar o projeto.

## Travessas do quadro ACM — 09/11
- O cálculo prioriza os centros das bandejas internas e acrescenta travessas onde necessário. Entre travessas, o espaçamento é de 100 a 150 cm. Vãos de ponta podem ser menores. A folga de 5 cm é medida da lateral do metalon até a emenda, e o ACM é posicionado com recuo de 0,5 cm do quadro em cada borda, sem redimensionar as emendas.
- Travessas verticais já previstas nas bandejas externas passam para o centro dessas bandejas quando a folga de emenda e os espaçamentos permitem. A distribuição interna e a horizontal são calculadas pelas mesmas regras anteriores.
- Testes locais passaram com bandejas verticais de 955 × 170 cm. A chapa de 1,50 m usa cinco travessas verticais internas, mais duas laterais centralizadas e uma horizontal. Os vãos na largura são 57, 130, 145, 145, 145, 145, 130 e 57 cm. A chapa de 1,22 m mantém as cotas anteriores.
- As duas chapas foram conferidas no navegador do NAS e a imagem foi validada pelo hash do HTML. A versão anterior foi preservada no contêiner de produção em `/tmp/acm-pontas.CkaFmj/index.html`.

## Correções preparadas em 28/10
- Um SVG real com letras formadas por contornos fechados e sem preenchimento revelou uma regressão: o cálculo dizia que o desenho estava vazio. A correção trata contornos fechados com traço como áreas quando não existe nenhuma forma preenchida visível; desenhos mistos mantêm contornos decorativos sem preenchimento. Os arquivos corrigidos estão ativos no contêiner, na fonte do NAS e na imagem construída.
- Modo central: formas que tocam a borda do viewBox também recebem uma distribuição central, com as margens preservadas.
- Importação: preserva estilos comuns de vetores do Corel, regra de preenchimento, linhas sem preenchimento e recortes locais; mantém bloqueio de scripts, imagens, textos editáveis e clones.
- A atribuição de LEDs manuais e movidos usa a forma efetivamente selecionada, inclusive letras sem LEDs automáticos. Reserva inválida, medidas fora dos limites e resultados desatualizados bloqueiam exportação.
- ACM: abas negativas, dimensões que não comportam o desconto do quadro e quantidades inválidas interrompem o cálculo com mensagem.
- Scripts do LED e do worker têm versão na URL para evitar que o navegador reutilize o código antigo após atualizar o NAS.
- PRs #2 e #3 integrados ao `main`; código sincronizado no NAS e em execução. Cópias anteriores dos arquivos foram preservadas temporariamente em `/tmp/led-fix-20261028/backup` e `/tmp/led-outline-backup-20261028`, que não sobrevivem à recriação. Os auxiliares de construção `planificador-build-20261028` e `led-build-contornos-20261028` terminaram e ficaram parados, sem portas publicadas; `planificador-led-manutencao` também foi parado.

## Validação e limites
- Testes locais: `node tests/led.test.js`, `node tests/led-svg.test.js`, `node tests/led-ui.test.js` e `node tests/acm-validation.test.js` passaram. Uma renderização SVG local confirmou preenchimento, contorno sem preenchimento e elementos ocultos.
- No navegador do NAS, a versão corrigida gerou 42 módulos no exemplo central, 90 na borda, 96 no preenchimento e 8,45 m de fita; a reserva negativa e a aba lateral negativa foram rejeitadas. A confirmação dos arquivos baixados e o teste com SVG real seguem pendentes.
- Em renderização e cálculo locais, o SVG real de contornos passou de máscara vazia para 12 elementos: 134 módulos no centro, 338 na borda e 466 no preenchimento, sem elementos vazios. O arquivo do cliente não foi adicionado ao repositório.
- No navegador do NAS, o teste sintético de contornos passou com vazado e desenho misto preservados; o exemplo padrão gerou 42 módulos com a nova versão.
- Distribuição geométrica indicativa para orçamento e montagem. Confirmar circuitos, fontes e uniformidade luminosa no projeto de instalação.

## Próximo passo
- Conferir a distribuição contínua e os arquivos exportados com um SVG de produção. Para reconstruir a partir do checkout local do NAS, sincronize primeiro a pasta com o GitHub.

## Fita de LED — 03/12
- O modo de fita acompanha o centro ou a borda em faixas contínuas e une fileiras vizinhas em zigue-zague no preenchimento, com ligações dentro da margem e fora dos vazados. Cada faixa respeita o intervalo de corte, a folga do contorno e os vazados. A prévia e os arquivos exportados usam o mesmo traçado. A metragem soma os comprimentos das faixas.
- As quatro suítes em `tests/` passaram. A regressão cobre faixa longa, curva, intervalo de corte, folgas, seleção do modo de fita e metragem com reserva.
- Publicado no contêiner `planificador-acm` em 03/12. Os quatro arquivos foram verificados por SHA-256. A imagem `planificador-bandejas-acm-planificador-acm:latest` foi reconstruída a partir do mesmo código e validada pelo auxiliar `led-build-fita-20261203`, sem portas publicadas. A versão anterior ficou em `/tmp/led-fita-anterior.JpfMHK` no contêiner ativo.
- No navegador do NAS, o exemplo em modo borda gerou quatro faixas contínuas, somando 8,75 m de fita e 9,65 m com reserva de 10%.
- Testes locais do zigue-zague cobrem as duas orientações, alternância das fileiras, vazados e comprimentos no intervalo de corte. No NAS, o exemplo de preenchimento produziu oito trechos em zigue-zague, com 14 m de fita e 15,4 m com reserva. A legenda e a tabela coincidiram para os três elementos.
- A revisão foi publicada no contêiner `planificador-acm`. A imagem `planificador-bandejas-acm-planificador-acm:latest` foi validada pelo auxiliar `led-build-zigue-revisao-20261203`. As cópias anteriores ficaram em `/tmp/led-zigue-zague-anterior.cEi` e `/tmp/led-legenda-anterior.dEOkGJ` no contêiner ativo.
