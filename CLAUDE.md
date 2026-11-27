# Contexto do Painel de Reagendamento v2 (Affectus)

Artefato: https://claude.ai/artifact/JmDzos4bmmNDP8og4mVjKJ (privado, da gestora).

## Documento mensal por paciente (decisão da gestora, 12/10/2026)
No fim de cada mês a gestora emite, para cada paciente, um documento com tudo o que foi reagendado no mês:
- datas das reposições (data da falta e data da reposição);
- especialidades;
- profissionais que atenderam o paciente;
- campo de assinatura do responsável pelo paciente.

Ao ser pedida a gerar esse documento, montar um por paciente a partir da coleção `sessoes` do banco do painel (campos `pac`, `dataOrig`, `data`, `ini`, `fim`, `esp`, `prof`, `status`), considerando só as sessões do mês e fora de "Sem retorno". Entregar em Word ou PDF, um por paciente.

## Relatório de biometria
Pacientes atendidos sem coleta de biometria (limite de 4 coletas por dia) ficam na aba Biometria, com histórico por paciente. O relatório do mês é anexado às guias.

## Regras já decididas
- Reposição: mesmo profissional, no dia em que o paciente já vem, horário mais próximo; sem vaga, horários exclusivos de reagendamento, Jusci (manhãs, Psicologia) e Malu (tardes, Fono, menos terça); demais casos, turno extra.
- Turno extra só abre com pelo menos metade dos horários preenchidos (4 de 8), em blocos contínuos. Custo: R$ 40,00 por hora, R$ 28,00 para Psicopedagogia.
- Não usar horários de outros profissionais da mesma especialidade (decisão de 12/10).
- Márcia Carla (TO) só atende a partir de 20/10.
- Não desfazer trabalho já feito pela equipe de reagendamento.

## Salas livres para novos atendimentos (27/11/2026)
Fonte: planilha `Mapa_de_salas_2026_1.xlsx`, aba visível "MAPA ATUALIZADO 2506" (as demais abas estão ocultas e são versões antigas).
Critérios da gestora:
- Não contar a sala 01 (uso reservado para outro projeto) nem a sala 18 (retirada da conta em 27/11).
- Livre = célula vazia que aparece branca: tanto pintada de branco quanto SEM COR e sem nome (corrigido em 27/11; antes só o branco pintado era contado). Cinza fica fora da conta. Célula vazia com cor (ex.: rosa) não conta.
- Funcionamento: seg a sex 08-12 e 13-19; sábado 08-13 (manhã 4 h, tarde 6 h, sábado 5 h).
- Cada dia tem duas colunas. Com uma coluna cinza, a outra vale o turno inteiro; com as duas ativas, cada uma vale metade.
- Formato do relatório: "sala X: dias disponíveis, N horas", em horas semanais e mensais (4 semanas e 4,33).

Resultado em 27/11/2026 (sem salas 01 e 18): 167 h/semana, 668 h/mês (4 sem.) ou 723 h/mês (4,33 sem.). Nenhuma sala 100% livre. Sábado responde por 30 h/semana.
- Sala 03: qua manhã, qui tarde, sáb manhã (parcial), 10,5 h
- Sala 04: seg/qua/sex manhã, ter/qui/sex tarde, sáb manhã (parcial), 17,5 h
- Sala 05: ter tarde, qua tarde (parcial), sáb manhã (parcial), 11,5 h
- Sala 06: seg manhã, 4 h
- Sala 07: seg manhã, 4 h
- Sala 09: seg manhã, ter manhã, sáb manhã (parcial), 6,5 h
- Sala 10B: ter/qui/sex manhã, sex tarde, sáb manhã (parcial), 20,5 h
- Sala 11: ter/qua/qui/sex tarde (metade de cada), 12 h
- Sala 12: sex manhã, qui tarde (parcial), sáb manhã (parcial), 9,5 h
- Sala 13: sáb manhã, 5 h
- Sala 14: seg manhã (parcial), 2 h
- Sala 15: qua/sex manhã, qua/qui/sex tarde, sáb manhã, 31 h
- Sala 16: seg manhã (parcial), qua manhã, seg/ter/qua tarde, 24 h
- Sala 17: seg manhã, sáb manhã, 9 h

Pendência: confirmar se a coluna da direita do sábado (M), quando vazia e sem cor, é horário real (afeta as 30 h de sábado).
