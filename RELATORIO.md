# Relatório Técnico — Roteiro de Laboratório

**Aluno:** Rafael Moura  
**Disciplina:** Laboratório de Desenvolvimento de Aplicações Móveis e Distribuídas  
**Professor:** Cristiano de Macedo Neto  

---

## Questão 1 — Backlog e Recusa de Conexões

### Observação experimental

Ao testar o `clientenervoso.py` (10 clientes simultâneos) contra o `servergargalo.py`, ocorreram erros de `ConnectionRefusedError` e `socket.timeout`. Contra o `server.py` (multithread), todos os 10 clientes foram atendidos sem falhas.

### Explicação técnica

O `servergargalo.py` usa `server.listen(1)`, limitando a fila de conexões pendentes (*backlog*) a um tamanho mínimo. Como ele é monotarefa e bloqueia por 5 segundos em cada atendimento (`time.sleep(5)`), não retorna ao `accept()` a tempo de aceitar novas conexões. Com 10 clientes simultâneos, a fila estoura e o SO recusa ou ignora os excedentes.

> O valor do backlog é tratado pelo kernel como uma *dica*, não um limite rígido, então o comportamento exato varia entre sistemas operacionais (macOS, Linux, Windows).

O `server.py` usa `server.listen()` com backlog padrão (geralmente 128+) e delega cada conexão a uma **thread** via `threading.Thread`. Isso libera o loop principal para aceitar novas conexões imediatamente, mantendo o backlog sempre vazio. As 10 threads executam em paralelo via troca de contexto do SO.

**Resumo:** O gargalo do `servergargalo.py` é backlog mínimo + processamento sequencial. O `server.py` resolve delegando conexões a threads, esvaziando a fila instantaneamente.

### Correção de deadlock no `clientenervoso.py`

A versão original do `clientenervoso.py` tinha um **deadlock**: chamava `recv()` sem enviar dados antes, enquanto o servidor também esperava dados via `recv()`. Ambos ficavam bloqueados indefinidamente. A correção foi adicionar o `send()` antes do `recv()` e aumentar o timeout de 2 para 10 segundos.

---

## Questão 2 — Custo de Recursos: Threads vs. Event Loop

### Observação experimental

No `server.py`, o pico observado foi de **11 threads ativas** (10 de atendimento + 1 principal), cada uma ativa por ~5 segundos. No `server_async.py`, todos os 10 clientes foram atendidos com **apenas 1 thread** (o Event Loop).

### Comparação de recursos

| Aspecto                  | Multithread (`server.py`)         | Assíncrono (`server_async.py`)      |
|--------------------------|-----------------------------------|--------------------------------------|
| Threads ativas (pico)    | 11                                | 1                                    |
| Memória por conexão      | 512 KB–8 MB (stack da thread)     | Poucos KB (estado da corrotina)      |
| Escalabilidade           | Limitada (milhares de threads)    | Alta (dezenas de milhares)           |

**Memória:** Cada thread exige uma pilha alocada pelo SO (512 KB–8 MB). Com 10.000 conexões, isso consumiria ~5 GB só em stacks. Corrotinas do asyncio ocupam poucos KB cada, pois armazenam apenas variáveis locais e ponto de suspensão.

**CPU:** No modelo multithread, o SO faz *Context Switch* entre todas as threads, salvando/restaurando registradores e cache. No modelo assíncrono, o chaveamento entre corrotinas ocorre em nível de aplicação — sem intervenção do kernel — com overhead muito menor.

### Conclusão

O modelo assíncrono é mais eficiente em memória e CPU para workloads de I/O. O multithread é mais simples, mas escala mal com muitas conexões, conforme documentado por Kegel (2006) em *"The C10K Problem"*.

---
