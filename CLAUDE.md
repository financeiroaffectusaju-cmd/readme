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
- Livre = célula pintada de branco. Cinza fica fora da conta. Células sem cor e sem nome não foram contadas como livres.
- Funcionamento: seg a sex 08-12 e 13-19; sábado 08-13 (manhã 4 h, tarde 6 h, sábado 5 h).
- Cada dia tem duas colunas. Com uma coluna cinza, a branca vale o turno inteiro; com as duas ativas, cada uma vale metade.
- Formato do relatório: "sala X: dias disponíveis, N horas", em horas semanais e mensais (4 semanas e 4,33).

Resultado em 27/11/2026 (sem salas 01 e 18): 32 h/semana, 128 h/mês (4 sem.) ou 139 h/mês (4,33 sem.). Nenhuma sala 100% livre.
- Sala 10B: ter manhã, qui manhã, 8 h
- Sala 11: ter tarde, qui tarde, 6 h
- Sala 12: sex manhã, 2 h
- Sala 16: seg manhã, qua manhã, seg tarde, 7 h
- Sala 17: seg manhã, sáb manhã, 9 h

Pendências: confirmar (1) se coluna cinza faz a outra valer o turno inteiro e (2) se células sem cor e sem nome contam como livres (cerca de 150 h/semana a mais, maioria nas salas 15 e 04).
