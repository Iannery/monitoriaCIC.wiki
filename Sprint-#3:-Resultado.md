# 1. Resumo da Sprint

Nessa sprint focamos todo o trabalho em mexer na documentação e na análise dos testes e do código em si, feitos pelas gemas _RDoc, Flog, RubyCritics, SimpleCov, RSpec e Cucumber_, para fazer com que o código tivesse melhor entendimento e fácil aprendizado para o trabalho de desenvolvedores futuros.

Conforme pesquisamos, vimos que a gema _RSpec_ e a _SimpleCov_ tem o mesmo objetivo, portanto decidimos por utilizar apenas a gema e os resultados do _RSpec_.

## 1.1. Análise dos Logs

Na seção 4 deste documento, temos os Logs de cada resultado apresentado das ferramentas de teste, que serão explicados abaixo:

### Cucumber: 
- Nós fizemos dois cenários, que comportam as quatro _issues_ apresentadas no nosso projeto.
- Podemos perceber que há um cenário de falha no Log, que tange a feature menuInscricao. Visto que nosso projeto comportava apenas as 4 issues resolvidas, e este era um problema que já existia antes mesmo de começarmos o projeto, não o corrigimos.

### Rspec:
- Fizemos os arquivos e os testes correspondentes a nossa _table_ Tarefas, como nos foi designado.
- No log do RSpec, podemos ver que há 6 cenários de falha, 4 correspondentes ao _disciplinas\_controller\_spec.rb_, uma correspondente ao _users\_controller\_spec.rb_ e a ultima correspondente ao _disciplina\_spec.rb_. Visto que esses testes já possuiam problemas antes de começarmos o projeto, não o corrigimos.
- Mesmo com esses erros, podemos observar que há uma cobertura total de 89.09%.
- Com relação aos nossos arquivos do RSpec, retirados do `/coverage/index.html` temos a tabela abaixo: 

```
+---------------------------------------+------------+
| File                                  | % covered  |
+---------------------------------------+------------+
| app/controllers/tarefas_controller.rb	|   93.94 #  |
| app/helpers/tarefas_helper.rb	        |   100.0 %  |
| app/models/tarefa.rb	                |   100.0 %  |
+---------------------------------------+------------+
```

### Flog e RubyCritcs

- No flog, não rodamos do programa inteiro, visto que este era muito grande. Rodamos apenas das partes a nós atribuidas, que foram os métodos presentes no `app/controllers/tarefas_controller.rb`.
- Nossos métodos todos tiveram score ABC menor que 10, o que é muito bom.
- No RubyCritics, todos os nossos arquivos tiveram rating de A, o que também é muito bom, tirando o nosso _Controller_ do Rspec, que, assim como todos os outros do respotiório, tiveram complexidade extremamente alta.

# 2. Retrospectiva
## 2.1. Pontos Positivos:

- Foi possível refatorar bem e objetivamente o código, e aplicar os testes necessários;
- Realizar todos os testes necessários.
- Do total de 23 pontos alocados para execução do projeto, foram concluídos 20 pela equipe de desenvolvimento.

## 2.2. Pontos Negativos:

- Mais uma vez nos deparamos com erros pertinentes ao repositório original, na própria master, que deveriam ter sido resolvidos pelos desenvolvedores anteriores ao nosso grupo;

## 2.3. Sugestões de Melhoria:

- Não tivemos ambientação dentro de sala de aula com os métodos, e os slides eram datados, portanto correr atrás das documentações e uso de algumas gemas foi algo que poderia ter sido evitado.

# 3. Análise do Scrum Master

Essa sprint foi bem corrida para todos os devs, passamos várias horas em conferências de audio para resolver os testes restantes, visto que as gemas foram apresentadas na ultima semana de aula, em que todos os devs estavam atolados com trabalho. Ao fim, deu tudo certo e conseguimos entregar a maioria daquilo que propusemos no início da sprint.

# 4. Logs de resultados
## Cucumber

```bash
Failing Scenarios:
cucumber features/menuInscricao.feature:13

55 scenarios (1 failed, 54 passed)
540 steps (1 failed, 4 skipped, 535 passed)
0m57.842s
```


# Rspec
```bash
Finished in 12.27 seconds (files took 6.21 seconds to load)
238 examples, 6 failures

Failed examples:

rspec ./spec/controllers/disciplinas_controller_spec.rb:87 \# DisciplinasController URL methods GET \#edit renders the :edit view
rspec ./spec/controllers/disciplinas_controller_spec.rb:99 \# DisciplinasController URL methods PUT \#update Happy Path redirects to the dashboard_disciplinas_path
rspec ./spec/controllers/disciplinas_controller_spec.rb:110 \# DisciplinasController URL methods PUT \#update Sad Path re-renders the :edit view
rspec ./spec/controllers/disciplinas_controller_spec.rb:123 \# DisciplinasController URL methods DELETE \#destroy redirects to the dashboard_disciplinas_path
rspec ./spec/controllers/users_controller_spec.rb:49 \# UsersController#create redirects the registered user to the dashboard
rspec ./spec/models/disciplina_spec.rb:48 \# Disciplina chave primaria :cod_disciplina e unica chave primaria duplicada

Coverage report generated for RSpec to /mnt/d/vitor/Documents/unb/7_SEMESTRE/es/monitoriaCIC/coverage. 547 / 614 LOC (89.09%) covered.


```

# Rails Stats

```bash
+----------------------+--------+--------+---------+---------+-----+-------+
| Name                 |  Lines |    LOC | Classes | Methods | M/C | LOC/M |
+----------------------+--------+--------+---------+---------+-----+-------+
| Controllers          |    851 |    642 |      16 |      98 |   6 |     4 |
| Helpers              |     32 |     28 |       0 |       4 |   0 |     5 |
| Jobs                 |      2 |      2 |       1 |       0 |   0 |     0 |
| Models               |    286 |    208 |       9 |      17 |   1 |    10 |
| Mailers              |     26 |     18 |       3 |       2 |   0 |     7 |
| Channels             |      8 |      8 |       2 |       0 |   0 |     0 |
| JavaScripts          |     55 |      4 |       0 |       1 |   0 |     2 |
| Libraries            |     76 |     54 |       0 |       0 |   0 |     0 |
| Cucumber features    |    593 |    412 |       0 |       3 |   0 |   135 |
+----------------------+--------+--------+---------+---------+-----+-------+
| Total                |   1929 |   1376 |      31 |     125 |   4 |     9 |
+----------------------+--------+--------+---------+---------+-----+-------+
  Code LOC: 964     Test LOC: 412     Code to Test Ratio: 1:0.4
```

# ABC score classe Tarefa Controller

```bash
flog -g app/controllers/tarefas_controller.rb
    44.5: flog total
     5.6: flog/method average

    28.2: TarefasController total
     9.9: TarefasController#index          app/controllers/tarefas_controller.rb:6-12
     9.7: TarefasController#create         app/controllers/tarefas_controller.rb:35-41
     8.5: TarefasController#update         app/controllers/tarefas_controller.rb:49-54
```


