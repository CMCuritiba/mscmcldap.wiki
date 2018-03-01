# Micro Serviços CMC
Retorna informação no formato JSON, que pode ser consumido por qualquer aplicação.

# Serviços disponívels

## /api/setores/
Retorna todos os setores ativos cadastrados.

## /api/pessoas/
Retorna todos os servidores cadastrados.

## /api/pessoas_setor/[set_id]/
Retorna todos os servidores cadastrados no setor (set_id) passado como parâmetro.

## /api/pessoa/[pes_matricula]/
Retorna o servidor com a matricula (pes_matricula) passada como parâmetro.

## /api/setor/[pes_matricula]/
Retorna o setor do servidor através da matricula (pes_matricula) passada como parâmetro.

## /api/funcionarios/
Retorna lista de todos os funcionários da CMC.

## /api/funcionario/[pessoa]/
Retorna o funcionário através do ID Elotech (pessoa)

## /api/funcionario_matricula/[matricula]/
Retorna o funcionário através da matricula


# Formato JSON

## Setor

* set_id : ID do setor
* set_nome : Nome do setor
* set_sigla : Sigla do setor
* set_id_superior : ID do setor superior a este setor
* set_ativo : Se o setor está ativo (neste caso sempre true)
* set_tipo : Tipo do setor

## Pessoa

* pes_matricula : Matrícula do servidor
* pes_nome : Nome do servidor
* set_id : Setor que o servidor está lotado

## Funcionario
* matricula : Matrícula do servidor
* pessoa : ID Elotech do servidor
* pes_nome : Nome do servidor
* funcao : Caso o servidor tenha algum cargo de chefia, volta o ID do mesmo
* set_id : ID do setor que o servidor está alocado
* ind_estagiario : Retorna o tipo do servidor (estagiário, efetivo, etc)


