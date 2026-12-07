# Avaliação da aplicação de heurísticas no treinamento de agentes por aprendizado por reforço em simulação automobilística

Ambiente tridimensional de corrida e protocolo experimental do trabalho de
conclusão de curso de Engenharia de Software (UniSATC, 2026), que investiga
**como mecanismos heurísticos influenciam o treinamento e o desempenho** de um
agente de aprendizado por reforço aplicado à condução autônoma.

O ambiente parte do exemplo *Hovercraft Racing* do
[godot_rl_agents_examples](https://github.com/edbeeching/godot_rl_agents_examples)
e foi reescrito: o veículo deixou de ser um aerobarco e passou a ter física de
automóvel em grandezas reais, com aderência lateral, círculo de tração e
direção sensível à velocidade. Essa troca é o que cria o objeto de estudo — sem
limite de aderência, qualquer curva é percorrível a qualquer velocidade e não
existe trajetória de menor tempo a ser descoberta.

## O que é comparado

A heurística **não comanda o veículo e não entra na recompensa**: ela entra como
percepção. Uma trajetória de menor tempo é calculada previamente, fora do
treinamento, e o que muda entre as condições é apenas como essa informação
geométrica chega às observações do agente.

| Condição | Observações | Argumento |
|---|---|---|
| Aprendizado por Reforço puro | 27, com pontos da linha central | *(nenhum)* |
| Heurística substitutiva | 27, com pontos amostrados sobre a trajetória calculada | `--linha_obs=<csv>` |
| Heurística aditiva | 27 + 3 desvios laterais em relação à trajetória | `--linha_desvio=<csv>` |

As duas condições heurísticas carregam o mesmo conteúdo informacional em
codificações diferentes — a substitutiva embute o desvio em coordenadas
normalizadas por 60 m; a aditiva o expõe como grandeza própria, normalizada
pela meia-largura da pista (4,5 m).

## Resultados

Oito execuções independentes por condição, 300 mil passos cada. Tempo médio de
volta, em segundos:

| Condição | Circuito de treinamento (694,02 m) | Circuito de avaliação (1.075,94 m) |
|---|---|---|
| Aprendizado por Reforço puro | 36,60 | 59,60 |
| Heurística substitutiva | 36,36 | 57,35 |
| Heurística aditiva | 36,97 | 55,71 |
| *limite calculado para a linha central* | *40,8* | *56,7* |

O circuito de avaliação é o Autódromo José Carlos Pace reduzido a 25%, **nunca
observado durante o treinamento**. No circuito de treinamento as três condições
são equivalentes; a diferença aparece apenas na transferência para geometria
não observada.

### Dados

As medições individuais que originaram essa tabela estão em
**[`dados/replicas_por_semente.csv`](dados/replicas_por_semente.csv)**: uma
linha por execução avaliada — 3 condições × 8 sementes × 2 circuitos, 48
linhas. Cada média acima é a média de `ritmo_s` das oito sementes da condição.

[`dados/README.md`](dados/README.md) descreve as colunas, traz o script que
recalcula as médias e os desvios a partir do CSV, e mostra como os índices de
desempenho e a lacuna de transferência são derivados.

## Requisitos

| Componente | Versão | Observação |
|---|---|---|
| Godot Engine | 4.7.1 **mono** | a variante mono é obrigatória: a inferência ONNX usa C# |
| .NET SDK | 8.0 | o SDK 7 não compila — `Godot.NET.Sdk` 4.7 exige `net8.0` |
| Python | 3.12 | apenas para o treino |

Pacotes Python:

```
pip install "godot-rl[sb3]" onnxscript
```

## Como rodar

O modo é escolhido na linha de comando, então o mesmo projeto (ou binário
exportado) serve para todos os usos.

**Dirigir** — `W` acelera, `S` freia, `A`/`D` esterçam:

```
Godot_v4.7.1-stable_mono_win64.exe --path . --modo=test_drive
```

**Verificar a física** — sonda automatizada, imprime as medidas em segundos:

```
Godot_v4.7.1-stable_mono_win64.exe --headless --path . \
  res://tests/car_probe.tscn --fixed-fps 500 --disable-render-loop
```

**Calcular a trajetória de referência** — curvatura mínima seguida de perfil de
velocidade quase-estático; gera o CSV usado pelas condições heurísticas:

```
python train/linha_otima.py
```

**Treinar** — dois processos. O Python é servidor e **sobe primeiro**:

```
python train/train_sb3.py --timesteps=300000 --speedup=20 \
  --experiment_dir=<pasta> --experiment_name=<nome> --seed=0 \
  --onnx_export_path=<pasta>/<nome>.onnx
```

```
Godot_v4.7.1-stable_mono_win64.exe --headless --path . --modo=training \
  --fixed-fps 2000 --disable-render-loop --voltas=<pasta>/voltas.csv
```

Acrescente `--linha_obs=<csv>` ou `--linha_desvio=<csv>` ao comando do Godot
para treinar nas condições heurísticas. Sem nenhum dos dois, é a condição de
Aprendizado por Reforço puro.

**Trocar de circuito** — carrega `res://pistas/<nome>.tres`:

```
... --pista=interlagos_reduzido
```

**Assistir ao agente treinado:**

```
python train/onnx_arquivo_unico.py <treino>.onnx model.onnx
Godot_v4.7.1-stable_mono_win64.exe --path . --modo=inference
```

O passo de conversão é obrigatório: o exportador do PyTorch 2.x grava os pesos
num arquivo separado e guarda o nome dele dentro do `.onnx`, o que quebra ao
mover o par. O utilitário reescreve tudo num arquivo só.

**Replicar o experimento** — `train/replicar.sh` encadeia os dois processos e
treina as sementes de cada condição no mesmo estado do código. Os caminhos do
Godot, do Python e das pastas de saída estão no topo do script.

Existe ainda `--modo=heuristica --linha=<csv>`, um piloto que **segue** a
trajetória calculada por controle clássico. Não é uma das condições comparadas
no trabalho — não há aprendizado nele —, serve como referência de execução da
trajetória.

## Interface de aprendizado

**27 observações:** velocidade longitudinal e lateral, taxa de guinada, ângulo
atual das rodas, três pontos da pista à frente (60 m) e 17 raios de um sensor
em leque de 360°. Na condição aditiva, mais três desvios laterais.

**3 ações contínuas:** `throttle`, `brake` e `steering`. Acelerador e freio são
independentes, o que permite *trail braking*.

**Recompensa:** 0,1 por metro de progresso ao longo do traçado, medido sobre a
linha central, mais uma penalização pequena por deslocamento em marcha a ré. O
episódio **encerra no primeiro contato** com os limites da pista — foi essa
escolha, e não uma penalização fixa, que impediu o agente de convergir para a
imobilidade.

**Episódio:** 3000 passos de física (50 s), definido em `reset_after` no
`CarAIController`. Vale apenas para o agente — quem dirige nunca é
reposicionado.

## O veículo

Física em grandezas reais, toda exposta no inspetor e **verificada por medição**
(`tests/car_probe.tscn`):

| parâmetro | valor |
|---|---|
| massa | 300 kg |
| velocidade de pico | 120 km/h |
| aceleração | 8,0 m/s² |
| frenagem | 14,0 m/s² |
| aderência | 1,50 g |
| esterço máximo | 30° |
| entre-eixos | 1,20 m |

São valores de escala de kart, escolhidos em função do tamanho do circuito: com
entre-eixos de 1,20 m e 30° de esterço, o raio mínimo de giro é de 2,08 m,
menor que o raio mínimo do traçado (2,62 m).

A aderência é um **orçamento único** dividido entre longitudinal e lateral pelo
círculo de tração — gastar aderência freando tira aderência para curvar. É esse
acoplamento que faz existir uma trajetória de menor tempo distinta do caminho
geometricamente mais curto.

A direção é sensível à velocidade: o curso útil do volante é limitado ao que a
aderência comporta, para o comando permanecer proporcional em qualquer
velocidade.

## Cronometragem

Instrumentação passiva (`scenes/car/cronometro.gd`): registra tempo de volta,
velocidade média e contatos com muro, sem encerrar episódio nem interferir na
simulação. Conta em tempo de **simulação**, então `--speedup` não altera os
tempos medidos.

Passando `--voltas=<caminho.csv>` grava um CSV; sem isso, imprime no console.

## Estrutura

```
addons/godot_rl_agents/   plugin de RL: sync, controladores, sensores, ONNX
dados/                    medições por semente que originaram as tabelas do TCC
pistas/                   traçados alternativos (Curve3D) carregados por --pista
scenes/car/               veículo, controlador de IA, cronômetro, trajetória
scenes/track/             pista procedural, cenário e troca de traçado
scenes/models/            modelos do veículo (Kenney Racing Kit, CC0)
tests/                    sondas de verificação da física e da cronometragem
train/                    treino, cálculo da trajetória e scripts de replicação
```

## Como citar

> MACEDO, Hian Rick Francesconi. **Avaliação da aplicação de heurísticas no
> treinamento de agentes por aprendizado por reforço em simulação
> automobilística**. 2026. Trabalho de Conclusão de Curso (Engenharia de
> Software) — Centro Universitário UniSATC, Criciúma, 2026.

## Licenças de terceiros

Modelos do veículo: [Kenney Racing Kit](https://kenney.nl/assets/racing-kit),
CC0. Licença em `scenes/models/`. Demais recursos herdados do repositório de
exemplos, em `asset-license.md`. O traçado do circuito de avaliação deriva de
dados do [OpenStreetMap](https://www.openstreetmap.org), sob licença ODbL.
