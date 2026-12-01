# Auditoria histórica Transpetro — 01/12/2026 (D−5)
Prova-alvo: 06/12/2026. CESGRANRIO, Engenharia de Telecomunicações. Sessão de revisão direcionada, não simulado independente. Questões adaptadas das provas de 2023, 2018 e 2012; edital atual como filtro. Tempo líquido não aferido.

## Resultado principal
| Prova | Acertos | Válidas | Aproveitamento |
|---|---:|---:|---:|
| 2023 | 26 | 27 | 96,3% |
| 2018 | 31 | 33 | 93,9% |
| 2012 | 19 | 23 | 82,6% |
| Total | 76 | 83 | 91,6% |

## 2023
Auditoria das 50 específicas; 27 adaptações contabilizadas. Erro em SONET STS-1 versus STM-1, corrigido no reteste (primeiro 1/2, depois 2/2). Exercícios adicionais fora do indicador principal: Brewster 3/3; Snell 1/2, seguido de ângulo crítico 1/1 e conceitual 1/1; horizonte rádio 4/5 (2/3 e 2/2). Ressonância LC revisada. Não há transcrição completa das respostas iniciais de 2023 no contexto disponível; não inventar.

## 2018
Rodadas 1–6: 5/6, 6/6, 6/6, 6/6, 5/6, 3/3 (somente itens pertinentes da rodada 6).
R1: Q23/24/26/49/63/65 originais — transponder, CWDM, QoS, IGMP, normal, densidade. Erro: suporte versus integridade de serviço; reforço de retenibilidade, corrigido após tentativas; normalização de densidade extra correta.
R2: Q37/58/59/60/61/29 — H.323 MCU, LGT, acesso VSAT, 700 MHz, PDFF, PoE.
R3: Q22/35/36/40/42/48 — MEF, checksum IPv4, TCP, fragmentação IPv6, piggybacking, MPLS.
R4: Q33/34/45/52/55/64 — SDH, WADM/OADM, HTTP/2, propagação Ku, Fresnel, Poisson.
R5 (Q25–30 adaptadas): respostas E D B E A C; gabarito C D B E A C. Erro AC-Raiz = ITI. R6 Q36 acertada no reteste.
R6 (Q31–36): WiMAX não respondida/excluída; NFS E (A), CIFS D (E), VSAT B (B), CIDR D (D), ICP C (C). NFS e CIFS não expressos no edital; excluídos do indicador direcionado, preservados no bruto. Resultado bruto 31/35, além de WiMAX não respondida. Atenção: NFS/CIFS podem se relacionar a Internet em sentido amplo, mas baixa prioridade.
Registros de respostas completas das primeiras quatro rodadas não disponíveis no contexto atual.

## 2012
| Rodada | Respostas | Gabarito | Acertos |
|---|---|---|---|
| 1 (Q01–06) | B A E A E B | B D C A E B | 4/6 |
| 2 (Q07–11) | D B A C A | D B E C A | 4/5 |
| 3 (Q12–17) | E B D A A B | E B D A C B | 5/6 |
| 4 (Q18–23) | D A E C B D | D A E C B D | 6/6 |
Mapeamento Q adaptada → Q original: 01→40 SMI/MIB; 02→41 multicast; 03→45 EtherType MPLS; 04→51 codecs; 05→53 R2; 06→60 NRZ/dispersão; 07→61 banda-distância; 08→64 CWDM; 09→65 espaçamento óptico; 10→68 perfis MEF; 11→70 TM/ADM/DXC; 12→26 canais Wi-Fi; 13→29 padrões Wi-Fi; 14→30 ad hoc; 15→38 RSTP; 16→39 VID; 17→46 César (adaptação simplificada); 18→50 H.323; 19→52 TDM; 20→54 QoS; 21→58 fading; 22→59 LED/LASER; 23→67 Metro Ethernet.
Reforços imediatos separados do diagnóstico:
- Multicast/EtherType: C A E B, gabarito igual, 4/4.
- Espaçamento óptico 1: E E vs C E, 1/2; espaçamento óptico 2: D B vs D B, 2/2.
- VLAN 1: B B vs D B, 1/2; VLAN 2: A D vs A D, 2/2.
Total reforços de 2012: 10/12. Quatro erros diagnósticos corrigidos ao fim da sessão.
WiMAX excluído; FDD/TDD mantidos como conceitos transversais. Auditoria não significa aplicação das 150 questões integrais, nem prova de cobertura total do edital.

## Flashcards e plano de retenção — 02/12
- SONET STS-1 = 51,84 Mbps; STM-1 = 155,52 Mbps = STS-3/OC-3.
- QoS telefonia: acessibilidade (estabelecer serviço), retenibilidade (manter serviço), integridade (qualidade enquanto em uso); distinguir suporte.
- ITI = AC-Raiz ICP-Brasil; AC emite/revoga; AR identifica/valida.
- Multicast: (S,G) árvore por origem; (*,G) compartilhada; RP em PIM-SM.
- EtherType MPLS histórico: 0x8847 unicast, 0x8848 multicast.
- WDM: delta lambda = (lambda_max − lambda_min)/(N−1); menor delta f no maior lambda. Aproximação GHz = c*delta lambda_nm/(n*lambda_nm²) se lambda medida na fibra; omitir n para comprimentos de onda no vácuo. Com n=1,5: 2e8*delta lambda_nm/lambda_nm². Exemplos 1 nm a 1500 nm → 88,9 GHz; 2 nm a 2000 nm → 100 GHz.
- VID: 12 bits → 4096 combinações, máximo 4095, 4094 utilizáveis. VID 0 marca prioridade, 4095 reservado.
- Retestar Brewster/Snell, horizonte rádio, LC, óptica, SONET e QoS, sem revisão prévia, com valores/enunciados novos. Retenção espaçada pendente.
- Descanso após sessão de 01/12. Sem tempo líquido estimado.

## Limitações
Resultados recuperados do diálogo e resumo da sessão; questões e respostas iniciais indisponíveis individualmente não reconstruídas. Não foi incluída nova validação externa nesta gravação. Não contabilizar reforços como acertos independentes nem estimar nota da prova oficial a partir do indicador.
