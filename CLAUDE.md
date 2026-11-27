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
Critérios da gestora (versão final, corrigida em 27/11):
- Não contar a sala 01 (uso reservado para outro projeto) nem a sala 18 (retirada da conta).
- As salas são COMPARTILHADAS: cada dia/turno tem duas células. O turno só é livre se as DUAS estiverem vazias (brancas, pintadas ou sem cor). Se uma tiver nome, o turno inteiro está ocupado.
- Cinza fica fora da conta: com uma célula cinza, vale só a outra (vazia = livre; com nome = ocupado).
- Célula vazia com cor (ex.: rosa) não conta como livre.
- Turno livre vale as horas cheias: manhã 4 h, tarde 6 h, sábado 5 h (seg a sex 08-12 e 13-19; sábado 08-13).
- Formato do relatório: "sala X: dias disponíveis, N horas", em horas semanais e mensais (4 semanas e 4,33).

Resultado em 27/11/2026 (sem salas 01 e 18): 109 h/semana, 436 h/mês (4 sem.) ou 472 h/mês (4,33 sem.). Nenhuma sala 100% livre. Sábado responde por 15 h/semana.
- Sala 03: qui tarde, 6 h
- Sala 05: ter tarde, 6 h
- Sala 06: seg manhã, 4 h
- Sala 07: seg manhã, 4 h
- Sala 10B: ter/qui/sex manhã, sex tarde, 18 h
- Sala 12: sex manhã, 4 h
- Sala 13: sáb manhã, 5 h
- Sala 15: qua/sex manhã, qua/qui/sex tarde, sáb manhã, 31 h
- Sala 16: qua manhã, seg/ter/qua tarde, 22 h
- Sala 17: seg manhã, sáb manhã, 9 h

Observações: sala 12 no sábado de manhã tem uma célula rosa vazia (deixada de fora). Salas 04, 09, 11 e 14 deixaram de ter turno livre com a regra das duas células.
