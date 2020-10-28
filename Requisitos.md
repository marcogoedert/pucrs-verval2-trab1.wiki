**[RF001]** O sistema deve suportar 3 tipos de salas:
- Pequena
- Grande
- Alto risco

**[RF002]** O sistema deve permitir que as salas tenham nome (Alfa, Beta, Gama etc.).

**[RF003]** O sistema deve permitir a parametrização dos custos/hora das salas, e estes são os custos padrão (iniciais):
- Pequena: R$ 400/h
- Grande: R$ 650/h
- Alto risco: R$ 1200/h

**[RF004]** O sistema deve permitir que reservas sejam cadastradas apenas no horário entre 6h e 22h.

**[RF005]** Há tempo mínimo de reserva:
- Para as salas de tipo Alto risco, o tempo mínimo é de 3 horas;
- Para os demais tipos de salas, o tempo mínimo é de 2 horas.

**[RF006]** O sistema deve aplicar um desconto de 10% para as reservas em salas de tipo Alto risco iniciadas antes das 10h.

**[RF007]** O sistema deve suportar médicos cirurgiões contendo CRM, nome e especialidade.

**[RF008]** O sistema deve permitir que reservas sejam cadastradas por médicos.

**[RF009]** Médicos de especialidade Dermatologia podem reservar apenas salas de tipo Pequena.

**[RF010]** Médicos de especialidades Cirurgia Cardiovascular e Neurologia podem reservas apenas salas de tipos Grande e Alto risco.

**[RF011]** As reservas devem ser cadastradas selecionando sala, médico e período futuro.

**[RF012]** O sistema não deve permitir mais de uma reserva na mesma sala e horário. Em outras palavras, uma sala só pode estar ocupada uma vez em um momento qualquer.

**[RF013]** O sistema deve permitir a exclusão de uma reserva apenas se esta estiver em uma data futura.

**[RF014]** O sistema não deve permitir a exclusão de uma reserva em andamento.

**[RF015]** O sistema não deve permitir a alteração de uma reserva.

**[RF016]** O sistema deve disponibilizar a lista de médicos. Nesta lista, deve conter o custo total gerado por cada médico.

**[RF017]** O sistema deve disponibilizar a lista de salas de cirurgia, permitindo a classificação e filtro por tipo. Nesta lista, deve conter o custo total gerado por cada sala.

**[RF018]** O sistema deve disponibilizar uma lista de reservas (no futuro).

**[RF019]** O sistema deve disponibilizar um relatório de alocações (ocupações de sala no passado), pesquisando por período, que deve ser especificado. Deve ser informado o custo total deste período.

