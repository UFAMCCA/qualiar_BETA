# QUALIAR-UFAM · Qualidade do ar, agora e nas próximas 24 horas

Site estático (GitHub Pages) do PCU UFAM e do CCA UFAM. Mostra a qualidade do ar medida pelas estações PurpleAir de Manaus e municipios onde a UFAM tem CAMPI, nas cinco classes do IQAr (CONAMA 506/2024), e a previsão hora a hora para as próximas 24 horas. Os focos de calor vêm do [MonitorBETA](https://ufamcca.github.io/MonitorBETA/), lidos do JSON que ele já publica. Dados de queimadas em eventos ativos vem do painel do fogo do CENSIPAM.

## Fontes e custo

| Dado | Fonte | Custo de acesso |
|---|---|---|
| PM2,5, umidade e temperatura dos sensores | API da PurpleAir, uma chamada por hora para todos os sensores da área urbana | Chave gratuita; a leitura consome "pontos" da conta. Uma chamada horária com 9 campos é o modo mais barato. O histórico horário (`--semear`) faz uma chamada por sensor e deve ser usado só na primeira vez |
| Temperatura, umidade, chuva e vento observados e previstos | [Open-Meteo](https://open-meteo.com), no ponto da estação NAMA | Gratuito, sem chave, para uso não comercial |
| Chuva observada | METAR dos aeroportos SBEG e SBMN ([aviationweather.gov](https://aviationweather.gov/data/api/)) e assinatura de chuva nos sensores PurpleAir; pluviômetro do INMET opcional | METAR e sensores: gratuito, sem chave. INMET: token pedido ao INMET, cadastrado como `INMET_TOKEN` (leitor não testado aqui) |
| Focos ativos, recém-extintos e limites municipais | MonitorBETA (INPE BDQueimadas e NASA FIRMS) | Gratuito; já é coletado pelo grupo |



## Publicar (uma vez)

1. Crie um repositório vazio (por exemplo `ufamcca/QUALIAR`) e envie o conteúdo desta pasta para a branch `main`, incluindo a pasta oculta `.github`.
2. Em **Settings → Secrets and variables → Actions**, cadastre a chave de leitura da PurpleAir como `PURPLEAIR_API_KEY`. Quando o token do INMET chegar, cadastre-o como `INMET_TOKEN`; sem ele, a coleta funciona e só pula o pluviômetro.
3. Em **Settings → Actions → General → Workflow permissions**, marque *Read and write permissions* (a coleta grava os dados no próprio repositório).
4. Em **Settings → Pages**, escolha *Deploy from a branch*, `main`, pasta `/docs`. O site fica em `https://ufamcca.github.io/QUALIAR/`.
5. Em **Actions → QUALIAR-UFAM (a cada hora) → Run workflow**, marque *semear* na primeira execução. Ela baixa as últimas 24 h de médias horárias de cada sensor, para o site já abrir com tendência e média de 24 h. Depois a coleta roda sozinha no minuto 12 de cada hora.
6. Confira o resultado: o topo do site mostra o estado de cada fonte (PurpleAir, Open-Meteo, METAR, MonitorBETA, INMET). Até a primeira coleta, a página avisa que ainda não há dados.

## Cidades com campus (seletor no topo do site)

Além de Manaus, o coletor calcula a qualidade do ar e a previsão para Itacoatiara, Parintins, Humaitá, Coari e Benjamin Constant. Cada cidade tem, em `scripts/config.py` (`REGIOES`):

- a estação central (nome exato na PurpleAir) e uma caixa com os sensores que entram na mediana da cidade;
- estações de referência do entorno, mostradas mas fora da mediana (a torre ATTO, para Itacoatiara e Parintins);
- a lista de municípios vizinhos. Os focos vêm direto do INPE e são atribuídos ao município pelo limite do IBGE, baixado uma vez e guardado em `docs/data/regioes/<cidade>/limites.geojson`. Em Benjamin Constant, focos a oeste da fronteira contam como "Colômbia e Peru".

Os dados de cada cidade ficam em `docs/data/regioes/<cidade>/`; os de Manaus continuam em `docs/data/`. O índice `docs/data/regioes.json` alimenta o seletor. Na primeira rodada de uma cidade, o coletor baixa 24 h de histórico dos sensores dela (uma vez). Cada cidade custa uma consulta a mais por hora à PurpleAir.

## Estação MIT_NAMA_UFAM (centro do método)

A estação PurpleAir da UFAM é o centro para distâncias e direções até os focos, os anéis de 50, 150 e 300 km e o ponto da meteorologia. O mapa da PurpleAir não mostra o número do sensor, mas a API devolve nome, número e posição de cada sensor na mesma resposta. O coletor procura o nome exato `MIT_NAMA_UFAM` (definido em `NAMA_NOME`, `scripts/config.py`) e guarda o número e a posição em `docs/data/historico.json`. Se numa hora o sensor não enviar dados, usa a última posição conhecida; só sem nenhum registro usa as coordenadas aproximadas do campus (`NAMA_LAT_PADRAO`, `NAMA_LON_PADRAO`). O site mostra um aviso nos dois casos. O número encontrado aparece no topo do método, no site, e em `docs/data/qualiar.json` (campo `nama.id`).

Se o sensor for privado na PurpleAir, a chave de leitura não o enxerga; nesse caso é preciso que o dono o torne público ou compartilhe a chave de leitura dele.

## O que roda a cada hora

1. **PM2,5.** Lê os canais A e B (cf_1) de cada sensor externo, descarta os que divergem mais de 5 µg/m³ e 70% (critério EPA) e aplica a correção da EPA para o canal cf_1 de Barkjohn et al. (2022, *Sensors* 22:9669): 0,524·x − 0,0862·UR + 5,75 até x = 570, transição até 611 e 4,21×10⁻⁴·x² + 0,392·x + 3,44 acima disso. Até 01/12/2026 o sistema usava por engano a equação por faixas do mapa de fumaça da EPA (coeficientes 0,786 e 0,69), que é para o canal cf_atm; aplicada ao cf_1 ela superestimava os valores acima de ~30 µg/m³. Na primeira coleta com o código novo, o histórico de cada cidade é convertido uma vez (`migrar_correcao`) e a validação antiga é guardada em `validacao_log_correcao_antiga.json`. O valor da cidade é a mediana das estações válidas. A tendência é a variação média por hora nas últimas 3 h.
2. **Tempo.** Temperatura, umidade, chuva, chance de chuva e vento para as próximas 72 h; dias sem chuva (dias locais com menos de 1 mm) e chuva acumulada em 7 e 30 dias.
3. **Focos.** Por município: ativos, recém-extintos (extinção estimada há até 12 h) e prováveis incêndios (foco ativo há 24 h ou mais, ou com 10 pixels ou mais, ou com FRP de 100 MW ou mais). Distância e rumo de cada foco medidos a partir da NAMA.
4. **Índice de fogo a barlavento (IFB).** Para cada foco e cada hora-alvo:
   - **Vento de transporte**: média vetorial de 30% do vento a 10 m e 70% do vento a 925 hPa (~800 m), porque a fumaça amazônica viaja sobretudo entre 600 e 1100 m.
   - **Tempo de viagem**: distância ÷ velocidade média do vento no trajeto. A fumaça que chega em t+h saiu do foco em t+h−T; o foco só conta se estava queimando nesse instante (focos já apagados ainda contam se a fumaça deles está a caminho; emissão futura decai em 8 h, ou 24 h para prováveis incêndios).
   - **Direção**: núcleo gaussiano no ângulo entre o rumo do foco (visto da NAMA) e a direção de onde vem o vento médio do trajeto. A largura vai de ±40° (vento de 1 m/s) a ±15° (5 m/s ou mais) e alarga quando o vento muda de direção no trajeto.
   - **Calmaria** (vento médio resultante < 1 m/s): sem direção; só focos a até ~20 km pesam.
   - **Intensidade**: FRP (ou número de pixels), descontada a fração injetada acima da camada limite (5% a 35%, crescendo com o FRP).
   - **Diluição e remoção**: `exp(−d/75 km)`, fator 1/U limitado a 0,5–2 e remoção pela chuva caída durante o trajeto.
   - `python scripts/cenarios.py` mostra o peso de cada município sob vento de N, NE, L, SE, S e calmaria, com os focos de uma rodada real do MonitorBETA.
5. **Chuva observada.** A "chuva passada" do Open-Meteo é saída de modelo, não medição, e pancadas de bairro escapam dos modelos globais. A cada hora o coletor registra a chuva que de fato caiu:
   - **Assinatura nos sensores:** temperatura 1,5 °C abaixo e umidade 7 pontos acima do que o ciclo diário previsto explica, em relação à hora anterior (provável), ou um desses sinais com queda de 20% do PM2,5 (possível).
   - **METAR:** chuva fraca, moderada, forte, pancada, trovoada, chuva recente (RE) e pancada nas proximidades (VCSH).
   - Uma hora tem chuva quando 15% dos pontos têm sinal ou o equivalente passa de 0,3 mm; é "não prevista" quando a previsão feita uma hora antes era menor que 0,2 mm.
   - No modelo: por 3 h após a chuva, o peso do fogo não é recalibrado, a queda não vira tendência e a fumaça removida volta com escala de 3 h; a chuva observada entra no trajeto da fumaça e uma pancada em curso continua um pouco nas 2 horas seguintes.
   - A validação separa as previsões com chuva não prevista no intervalo.
5a. **Versão publicada: conjunto ENS (desde 09/11/2026).** A previsão dos cartões, do boletim e das notas é a média simples de três previsões (`ENS_MEMBROS` em `config.py`): F24P (a F24 com o perfil horário típico de cada cidade), CAMS ajustado ao medido e persistência (o valor medido agora). No teste fora da amostra com as previsões de 20/10 a 09/11 (Manaus, Itacoatiara e Parintins), errou de 5% a 18% menos que a F24 em 6, 12 e 24 h, sem perder acerto de classe; escolher a cada dia a variante que foi melhor nos últimos dias deu resultado pior que a média. A F24 segue no gráfico como "F24 (anterior)". Para voltar, basta `MODELO_PUBLICADO = "F24"`.
5b. **Fumaça distante e madrugada (variante F24R, em teste).** Focos fora dos 13 municípios (Pará, sul do Amazonas, Rondônia, Roraima...) vêm direto dos arquivos públicos do INPE (`focos/csv/10min` e `diario/Brasil`, os mesmos que o MonitorBETA baixa), agregados por célula de 0,25° e por hora em `docs/data/fogo_regional.json`. Para cada hora-alvo, uma retrotrajetória de 60 h parte da NAMA seguindo o vento a 925 hPa numa grade de 24 pontos do Open-Meteo; soma-se o que queimava perto do caminho (núcleo gaussiano de 30 km + 2,5 km por hora de viagem), com perda por diluição (36 h) e chuva no caminho. O índice (IFR) vira µg/m³ por um peso calibrado nas últimas 72 h. Um fator de madrugada (até 2,5×, entre 03h e 10h) multiplica a fumaça quando a noite anterior teve camada de mistura abaixo de 300 m e vento a 925 hPa forte. Para recalcular as últimas 60 h de uma vez: **Run workflow** com *diagnostico* marcado (grava `docs/data/diagnostico_regional.json`).
5c. **Painel do Fogo, vento em alturas, ventilação e ilha de calor (variante F24U, em teste desde 20/10/2026).**
   - Os focos de cada cidade vêm do MonitorBETA (`data/<regiao>/focos.geojson`), junto com a cópia do Painel do Fogo do Censipam (`censipam.json`). Um foco dentro de um evento do Painel pesa mais na emissão de fumaça, conforme a área do evento (×1 a ×3), e um evento ativo há 3 dias ou mais, ou com 5 km² ou mais, conta como provável incêndio. Alertas de atividade do GOES informam a potência atual do fogo.
   - Vento a 10 m, 925 hPa (~800 m) e 850 hPa (~1.500 m), mostrado no site. Na F24U a fumaça distante é a média das trajetórias a 925 e 850 hPa.
   - Coeficiente de ventilação = camada de mistura × vento médio dentro dela. Com ventilação fraca, a fumaça que já está na cidade demora mais a sair (o tempo de decaimento cresce até 2,5×).
   - Ilha de calor: diferença entre a temperatura dos sensores PurpleAir e a do modelo, comparada com o normal daquela hora nos últimos 14 dias. À noite, cada 1 °C acima do normal alonga o decaimento em 15%.
   - O site mostra a versão publicada e a versão em teste com maior acerto de classe a 6, 12 e 24 h, escolhida automaticamente; as demais seguem no JSON.
5d. **Camada limite corrigida (variante F24L, em teste desde 20/10/2026; `scripts/camada.py`).**
   - A altura da camada de mistura do Open-Meteo erra na Amazônia: de dia, por um fator; no fim da tarde, cai cedo demais; à noite, não acompanha a medida hora a hora (Dias-Júnior et al., 2022, *Remote Sensing* 14, 4561; Souza et al., 2023, *Ciência e Natura* 45, e80266).
   - Correção (eq. 2 de Dias-Júnior et al.): 12–17 UTC (08h–13h), (1 + α) × altura do modelo; 18–23 UTC (14h–19h), (1 + α) × máximo do dia × sen[π(t − 12)/12]; 00–11 UTC (20h–07h), 150 m fixos (camada estável noturna indicada pela especialista do grupo; o que o ceilômetro vê a 400–500 m é a camada residual). Testado contra os horários 06h/14h/18h: desempenho igual, mas com estes o α não encosta no limite.
   - **Fator de correção por município (α).** Como Manaus e as cidades do interior não são a ATTO (floresta, α = −0,12) nem o T3 (pasto, +0,15 a +0,30), cada cidade calibra o seu α com os próprios sensores, a cada hora, com as últimas 72 h, junto com o peso da fumaça distante; cada rodada move α só 30% em direção ao melhor valor (faixa de −0,30 a +0,50). Fica no `historico.json` de cada cidade (`estado.alfa_camada`) e aparece no site, em "Como a previsão é feita". Parte de 0, ou de `alfa_camada` na entrada da cidade em `REGIOES` (`config.py`). Cidades com menos de 12 h úteis mantêm o valor de partida.
   - Fumaça distante no chão = IFR (925 e 850 hPa) × fator de madrugada × (800 m / camada corrigida)^0,25. A ventilação usa a camada corrigida e o vento das alturas que estão dentro dela.
   - Testada antes contra 145 h reais (14–20/10): a forma "a fumaça só chega ao chão quando a camada alcança a altura de transporte" não explicou nada (correlação ~0), porque a anomalia é máxima às 05–08h, com a camada no mínimo. Com diluição (versão final: 150 m à noite e horários do artigo), a correlação foi 0,80 (F24R: 0,75) e, calibrando na primeira metade, o erro na segunda caiu de 39,3 para 34,0 µg/m³.
   - Ficam registrados para teste futuro, sem entrar na previsão: vento e temperatura a 950 hPa, IFR a 950 hPa, diferença de temperatura potencial entre 950 hPa e 2 m e número de Richardson entre 10 m e 950 hPa (`modelo.camada.horas`).
6. **Previsão (modelo v0).** `PM(t+h) = [PM_base + E(h) · R(h)] · D(h)/D(0)`, com
   - `E(h) = E0 · e^(−h/τ) + K · IFB(h) · (1 − e^(−h/τ)) + tendência amortecida`: a anomalia atual decai e é substituída pelo que o vento traz dos focos;
   - `R(h) = e^(−λ · chuva acumulada até h)`: remoção pela chuva prevista;
   - `D(h)`: camada de mistura (altura da camada limite prevista, ou curva diurna típica).
   - `K` é recalibrado a cada hora pela razão entre a anomalia observada e o IFB atual.
   - A faixa "provável entre" e a chance de cada classe vêm de um erro log-normal que cresce com o horizonte.
7. **Classes.** Valor horário (indicativo) e média móvel de 24 h combinando horas observadas e previstas (classe oficial do IQAr).
8. **Validação.** As previsões de +1, +3, +6, +12 e +24 h ficam em `docs/data/validacao_log.json`. Quando a hora chega, são comparadas com a mediana observada nos próprios PurpleAir: erro médio, viés, acerto de classe e erro da persistência.

## Calibração (em curso)

Os coeficientes do modelo v0 (`PM_BASE`, `TAU_PERSIST_H`, `K_FOGO`, `IFB_L_KM`, `IFB_TAU_H`, `LAMBDA_CHUVA`) são valores iniciais de bom senso físico, todos em `scripts/config.py`. Com algumas semanas de `historico.json` e `validacao_log.json`, eles devem ser ajustados pelo erro contra a persistência. Com uma estação seca inteira, o modelo v0 é substituído pelo LightGBM multi-horizonte descrito no artigo, mantendo o mesmo arquivo de saída.

## Rodar localmente

```bash
python scripts/qualiar.py --teste      # PM2,5 e tempo sintéticos + cópia real dos focos em scripts/amostra
cd docs && python -m http.server 8000  # abrir http://localhost:8000
```

Com `PURPLEAIR_API_KEY` no ambiente, `python scripts/qualiar.py` faz a coleta real. Só usa a biblioteca padrão do Python 3.10+.

## Arquivos de dados (`docs/data`)

| Arquivo | Conteúdo |
|---|---|
| `qualiar.json` | tudo o que o site mostra: estações, mediana, tendência, tempo, focos por município, IFB, previsão, validação |
| `focos_pontos.geojson` | focos ativos e recém-extintos com distância e rumo a partir da NAMA |
| `limites.geojson` | limites municipais (cópia do MonitorBETA) |
| `historico.json` | mediana horária das últimas 96 h, valores por estação (PM2,5, umidade, temperatura), registro horário de chuva prevista e observada (31 dias) e o último estado seco do modelo |
| `fogo_regional.json` | focos do INPE fora dos 13 municípios, por célula de 0,25° e hora (72 h) |
| `diagnostico_regional.json` | IFR, fator de madrugada, mediana observada e origem por estado, hora a hora (só com *diagnostico*) |
| `validacao_log.json` | previsões emitidas e observações correspondentes (60 dias) |

## Envio de boletins
A versão atual envia automaticamente o https://github.com/UFAMCCA/qualiar_BETA/boletins.json e https://github.com/UFAMCCA/qualiar_BETA/boletim/atual/municipio.png diretamente para e-mail e telegram configurado

**Critério da média de 24 h nas notas técnicas (desde 09/11/2026).** A média usada nos níveis B (acima de 50) e C (acima de 75) é a das 24 h que terminam no início do turno a que a nota se refere, juntando as horas já medidas com as previstas: no boletim das 20h30 e das 02h30, até as 06h; no das 08h30, até as 12h; no das 14h30, até as 19h (`FIM_MEDIA24` em `scripts/boletim.py`). Assim, uma melhora prevista para a madrugada (chuva, dispersão) entra na decisão. Se faltarem horas (menos de 18), vale a média das últimas 24 h medidas. A nota mostra as duas médias.
