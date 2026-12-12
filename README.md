<p align="center">
  <img src="docs/img/sabia.png" alt="Sabiá-laranjeira, símbolo do Sabiá Live" width="160">
</p>

<h1 align="center">Sabiá Live</h1>

Plugins VST3 para voz e banda **ao vivo**: afinação natural, outras vozes, limpeza de ruído, controle de microfonia e um controlador MIDI automático.
Cada plugin faz uma coisa só, gasta menos de 1 % de um núcleo do processador e adiciona pouca ou nenhuma latência.
Assim cabem dezenas de instâncias na mesma sessão sem travar a DAW.

**Versão 0.3.7 (testes)** • Windows 64 bits • VST3 • gratuito, inclusive para uso profissional ([licença](#licença))

[**Baixar o instalador**](https://github.com/RubensLuteroDev/sabia-live/releases)

![Sabiá Tunes](docs/img/SabiaTunes.png)

## Novidades da 0.3.7

- **Novo plugin: Sabiá MIDI Play**, um controlador MIDI automático. Ele toca em MIDI o **acorde** que o Sabiá Generation detecta no teclado ou violão, a **melodia** da voz principal (Sabiá Tunes), ou os dois juntos. Coloque um instrumento virtual depois dele (Splice Instrument, Kontakt, ReaSynth...) e esse instrumento acompanha a banda sozinho.
- Funciona no **REAPER**. O Pro Tools (AAX) ainda não é suportado.
- Os outros plugins não mudaram. O Sabiá MIDI Play só lê o Sabiá Link: o Tunes e o Generation funcionam exatamente como na 0.3.6.

## Novidades da 0.3.6

- **Sabiá Anti-feedback, corte completo:** antes o filtro podia parar em cerca de -9 dB e parte do apito continuava passando. Agora ele continua aprofundando enquanto ainda sobrar apito naquela frequência, até a **Profundidade máxima**.
- **Sabiá Anti-feedback, microfonia grave:** nova análise separada para 50–280 Hz, com resolução cerca de 4 vezes maior. Antes o plugin não procurava nada abaixo de 100 Hz. Voz grave, nota sustentada de teclado e bumbo continuam sem filtros.
- Instalação: explicação do erro **0xc0e90002** (Controle Inteligente de Aplicativos do Windows 11).

## Novidades da 0.3.5

- **Sabiá Generation:** novo motor de cantores com marcas de pitch mais estáveis e menos coloração metálica.
- A soprosidade agora vem dos agudos da própria voz. O ruído branco artificial foi removido.
- Duplas e corais têm variações próprias de fase, formante, entrada, vibrato e afinação. Os estilos ficaram mais distintos.
- O antigo preset infantil, que forçava demais uma voz adulta, virou **Coral jovem**.
- Os corais usam até 2 cantores completos por parte e até 3 partes. Isso evita empilhar cópias iguais e reduz o processamento.

## Novidades da 0.3.4

- **Sabiá Clean, captura do vazamento:** novos botões **Capturar**, **Limpar**, **Salvar** e **Abrir** guardam o espectro do vazamento de um microfone e passam a retirá-lo. A captura vai no projeto e pode ser salva em arquivo (`.sabiacap`).
- **Sabiá Clean, modo Ao vivo:** o redutor aprende o piso de ruído em poucos segundos (antes podia levar dezenas de segundos) e chega a cerca de 20 dB de redução em ruído constante.
- A janela do Sabiá Clean ficou mais alta (1000 x 536).

## Os plugins

| Plugin | O que faz | CPU* | Latência |
|---|---|---|---|
| **Sabiá Tunes** | Afinação natural da voz. Detecta o tom sozinho e preserva vibrato, melisma e a expressão do cantor. | 0,23 % | 1,0–2,6 ms |
| **Sabiá Generation** | Outras vozes (até 3 partes; até 6 fontes no coral) numa sala virtual. No modo **Referência de notas**, fica no canal do teclado ou violão e guia o tom das vozes do grupo. | 0,52 % (1 voz) | 0 ms na voz original |
| **Sabiá Clean** | Ruído da rede elétrica (50/60 Hz) e ruído de fundo, em microfones e instrumentos. Isola peças de bateria. | 0,18 % | 0 ms (Ao vivo) / ~11 ms / ~43 ms |
| **Sabiá Anti-feedback** | Encontra e corta a microfonia sem filtrar voz, guitarra ou baixo. | 0,23 % | 0 ms |
| **Sabiá MIDI Play** | Controlador MIDI automático: toca o acorde do instrumento e/ou a melodia da voz num instrumento virtual. | 0,15 % | 0 ms (o acorde chega ~0,2–0,3 s depois do músico) |

\* Porcentagem de um núcleo, medida num host VST3 de teste a 48 kHz. O dobro de um show com banda completa
(10 vozes, 4 harmonizadores e 6 instrumentos) usa cerca de 10 % de um núcleo.

## Instalação

1. Baixe `SabiaLive-0.3.7-Setup-Windows-x64.exe` em [Releases](https://github.com/RubensLuteroDev/sabia-live/releases).
2. Execute o instalador. Os plugins vão para `C:\Program Files\Common Files\VST3`.
3. Na DAW, peça para procurar novos plugins. Eles aparecem como **Sabiá Tunes**, **Sabiá Generation**, **Sabiá Clean**, **Sabiá Anti-feedback** e **Sabiá MIDI Play** (este último na lista de instrumentos, VSTi).

O instalador ainda não tem assinatura digital, então o Windows pode mostrar "O Windows protegeu o computador".
Clique em **Mais informações** e depois em **Executar assim mesmo**.

### Erro 0xc0e90002 ao abrir o plugin

Se a DAW mostrar uma mensagem como *"...Sabiá Tunes.vst3 não foi projetado para ser executado no Windows ou contém um erro... Status de erro 0xc0e90002"*,
quem bloqueou foi o **Controle Inteligente de Aplicativos** (Smart App Control) do Windows 11. Esse recurso não deixa carregar DLLs sem assinatura digital, e um plugin VST3 é uma DLL. O arquivo não está corrompido, e reinstalar não resolve.

1. Abra **Segurança do Windows → Controle de aplicativos e navegador → Configurações do Controle Inteligente de Aplicativos**.
2. Se estiver **Ativado** (ou em **Avaliação**), mude para **Desativado**.
3. Reabra a DAW e procure os plugins de novo. No REAPER: *Preferences → Plug-ins → VST → Re-scan*.

Atenção: depois de desativado, o Windows só deixa religar o Controle Inteligente de Aplicativos reinstalando ou restaurando o sistema. O Windows não permite liberar só um arquivo. O antivírus (Microsoft Defender) continua ligado normalmente.

## Primeiros passos

**Ordem na faixa de voz de acordo com a necessidade, primeiro limpar o som depois afinação:** Sabiá Clean → Sabiá Anti-feedback → Sabiá Tunes → Sabiá Generation.

1. Em cada faixa de voz, escolha o **tipo de voz** de quem canta (Soprano, Contralto, Tenor ou Barítono).
2. Deixe o **Tom** em **Auto (detectar)**. O plugin descobre o tom pela música.
3. Coloque todas as vozes da mesma banda no mesmo **GRUPO** (A, B, C ou D). Elas passam a compartilhar o tom e a voz principal.
4. Na voz principal, deixe **Função** em "Voz principal". Nos backings, use "Segunda voz / Backing".

Os plugins não pedem configuração de roteamento. Plugins do mesmo grupo se comunicam sozinhos dentro do computador (Sabiá Link).

## Como funciona o afinador (Sabiá Tunes)

O Sabiá Tunes separa **a nota que o cantor quis cantar** da **expressão** com que ele canta.

1. **Detecção.** A cada instante, o plugin mede a frequência da voz em duas etapas: uma estimativa rápida e depois um refino só em volta dela.
   A faixa de detecção depende do tipo de voz: Soprano de 150 a 1200 Hz, Contralto de 110 a 900 Hz, Tenor de 85 a 700 Hz e Barítono de 65 a 520 Hz.
2. **Centro da nota.** O plugin calcula o centro da nota, descontando o vibrato. É esse centro que ele compara com a afinação certa.
3. **Correção constante dentro da nota.** O plugin desloca a nota inteira pelo mesmo tanto, sem achatar o pitch.
   Por isso o vibrato, os ornamentos e a respiração passam intactos e a voz não soa robótica.
4. **Ataque preservado.** A correção entra em rampa no começo da nota, então a "escorregada" natural da entrada (scoop) continua lá.
   Em notas rápidas em sequência (melisma), a correção é mais leve.
5. **Tolerância humana.** Desvios muito pequenos não são corrigidos. O knob **Naturalidade** controla quanto:
   0 % é precisão máxima e 100 % é mais solto e humano. O padrão é 55 %.
6. **Escolha da nota.** O plugin prefere as notas do tom da música. Notas fora do tom, quando cantadas com clareza ou repetidas na música, são respeitadas.
   Enquanto o tom ainda não foi detectado, ele afina pela nota mais próxima (modo cromático).

A latência é de meio período de uma nota típica do tipo de voz: cerca de 1,0 ms para soprano e 2,6 ms para barítono.

### De onde vem o tom

Com **Tom** em **Auto**:

- se o grupo tiver um Sabiá Generation em **Referência de notas**, o tom do instrumento manda (o painel mostra "pelo teclado");
- senão, o plugin detecta o tom pela própria melodia somada às notas das outras vozes do mesmo grupo.

Se você já sabe o tom, escolha-o na lista (por exemplo "Ré maior"). Assim o plugin não precisa detectar.

### Controles

| Controle | O que faz |
|---|---|
| **Tipo de voz** | Define a faixa de detecção e a latência. Escolha a voz de quem canta. |
| **Tom** | Auto (detectar) ou um tom fixo, maior ou menor. |
| **Estilo** | Ajusta o comportamento ao gênero: Pop, Gospel, Worship, Coral, Rock, Lírico, Sertanejo, MPB / Bossa, Samba / Pagode, R&B / Soul. Veja a tabela abaixo. |
| **Função** | Voz principal ou Segunda voz / Backing. A segunda voz acompanha a principal do grupo e evita notas que choquem com ela. |
| **Grupo** | A, B, C ou D. Vozes do mesmo grupo compartilham o tom e a voz principal. |
| **Naturalidade** | 0 % = precisão máxima, 100 % = mais solto. |
| **Sustentar** | Segura as notas longas para que não "escorreguem". Com ele ligado, o knob **Vibrato** define quanto do vibrato do cantor passa (0 % = nota reta, 100 % = vibrato intacto). |
| **Cantor iniciante** | Para quem canta a música inteira um pouco acima ou abaixo da banda, por exemplo sempre 30 cents abaixo. O plugin aprende esse desvio em cerca de 3 segundos, escolhe a nota que a pessoa quis cantar e leva até a afinação da banda. Use com Naturalidade baixa. |
| **Volume da voz** | Volume de saída da voz afinada. |

O que cada **Estilo** muda:

| Estilo | Comportamento |
|---|---|
| Pop | Equilibrado. É o ponto de partida. |
| Gospel, R&B / Soul | Mais liberdade para blue notes e para notas fora do tom, com correção mais leve em melismas. |
| Worship | Tolerância maior e ataque mais lento. A segunda voz pode usar 2ª, 7ª e 9ª. |
| Coral | Mais rigor com o tom e afinação justa nas terças e sextas contra a voz principal. |
| Rock | Tolerância maior, libera blue notes e preserva mais o ataque. |
| Lírico | Janela de vibrato mais larga (vibratos amplos) e afinação justa parcial. |
| Sertanejo | Próximo do Pop, com um pouco mais de rigor no tom. |
| MPB / Bossa, Samba / Pagode | Aceitam mais notas fora do tom e acordes com extensões. |

### Presets

| Preset | Quando usar |
|---|---|
| Natural (padrão) | A maioria dos casos. |
| Ao vivo - Precisão | Quando a afinação precisa ficar bem no centro (Naturalidade 20 %). |
| Balada suave (bem humano) | Músicas lentas, com a correção quase imperceptível (85 %). |
| Gospel, Worship, Coral, Rock, Sertanejo, MPB / Bossa | Já trazem o estilo e a naturalidade certos para o gênero. |
| Notas longas retas | Liga o Sustentar com pouco vibrato. |
| Cantor iniciante | Liga o modo Cantor iniciante com precisão máxima. |

## Sabiá Generation: outras vozes

![Sabiá Generation](docs/img/SabiaGeneration.png)

O Sabiá Generation cria até **3 partes de outras vozes** a partir da voz da faixa. Cada parte pode ser um cantor ou uma dupla; juntas, as três partes formam corais de até 6 fontes independentes. A voz original passa sem latência.
As vozes geradas entram de 20 a 50 ms depois, como cantores de verdade.

- **Voz de entrada, Tom, Estilo e Grupo** funcionam como no Sabiá Tunes.
- **Voz original:** "Passa (mesma faixa)" mantém a voz original junto com as vozes geradas. "Muda (faixa auxiliar)" deixa sair só as vozes geradas. Use esse modo numa faixa auxiliar que recebe a voz por envio.
- Para cada voz (1, 2 e 3):
  - **Tipo de voz:** Soprano, Contralto, Tenor ou Barítono, que define o timbre do cantor gerado.
  - **Intervalo:** Uníssono (dobra), 3ª acima, 3ª abaixo, 4ª acima, 5ª acima, 5ª abaixo, 6ª abaixo, Oitava acima ou Oitava abaixo. Os intervalos seguem a escala do tom, então a 3ª pode ser maior ou menor conforme a nota.
  - **Caráter:** Cantor individual, Dupla, Coral contemporâneo, Coral adulto, Coral jovem ou Coral worship. Os modos de coral criam dois cantores diferentes por parte; combinando as três partes, o conjunto chega a seis fontes.
  - **Volume, ângulo e distância:** a posição do cantor numa sala virtual, em relação a um microfone fixo. Arraste os pontos 1, 2 e 3 no desenho da sala. Duplo clique volta ao padrão.

Quando há uma Referência de notas no grupo, as vozes geradas preferem as notas do acorde que o instrumento está tocando.

Com **Tom** em **Auto**, as vozes em 3ª, 4ª, 5ª e 6ª só entram depois que o plugin detecta o tom, o que leva de alguns segundos a cerca de 15 s. Uníssono e oitava funcionam desde o início. Para as vozes entrarem logo, escolha o tom na lista ou use a Referência de notas.

### Referência de notas (teclado, piano ou violão)

1. No canal do instrumento, coloque um Sabiá Generation.
2. Escolha **MODO > Referência de notas** ou o preset "Referência de notas (teclado)".
3. Use o mesmo grupo das vozes.
4. Quando o instrumento toca, o plugin mostra **OUVINDO**. As vozes do grupo mostram "Referência de notas do grupo: OUVINDO".

O som do instrumento passa sem mudança e sem latência. Não é preciso criar envio (send) nem fazer roteamento.

## Sabiá Clean: ruído

![Sabiá Clean](docs/img/SabiaClean.png)

- **Sinal:** "Microfone (voz)" aprende o ruído nas pausas da voz. "Instrumento" aprende enquanto o instrumento toca.
- **Filtro de rede elétrica:** acha sozinho a rede (50 ou 60 Hz) e retira o zumbido e seus harmônicos com filtros estreitos, sem latência.
  O knob **Harmônicos da rede** define quantos tratar: 8 para graves, e de 16 a 24 para captador single coil e DI.
- **Corte de graves:** 60, 80, 100 ou 120 Hz, a 24 dB/oitava. Tira ronco de palco, vento e estalos de "p".
- **Redução de ruído:** chiado, ar-condicionado e vazamento. 0 % desliga. O modo define a latência:
  - **Ao vivo (0 ms):** redução por faixas, ideal para palco;
  - **Estúdio (~11 ms):** mais precisa;
  - **Gravado (~43 ms):** mais resolução, para material gravado (a DAW compensa a latência).
- **Peça da bateria:** em microfones de bateria, escolha a peça (bumbo, caixa, chimbal, tons...). A Redução passa a retirar o vazamento das outras peças.
- **Captura do vazamento (novo na 0.3.4):** retira o que vaza de outros instrumentos para um microfone, por exemplo a banda no microfone do sax.
  1. Deixe o vazamento tocar **sem** o instrumento daquele microfone e aperte **Capturar**. Aperte **Parar** depois de 5 a 20 s (a captura para sozinha em 30 s).
  2. Suba o botão **Redução**: a captura só age com a redução acima de 0 %.
  3. **Usar captura** liga e desliga. **Nível da captura** (de -12 a +12 dB): mais retira mais vazamento, mas pode afetar o instrumento.
  4. A captura vai junto com o projeto e com os presets da DAW. **Salvar...** e **Abrir...** gravam e leem um arquivo `.sabiacap`, para reutilizar em outros projetos, outras DAWs e outros computadores.

  Funciona melhor com vazamento contínuo (teclado, violão, baixo, ar-condicionado) nos modos Estúdio e Gravado. Pancadas de bateria rendem menos, e o modo Ao vivo aproveita pouco, porque usa só 6 faixas.

## Sabiá Anti-feedback: microfonia

![Sabiá Anti-feedback](docs/img/SabiaAntiFeedback.png)

O plugin procura apitos que crescem e se mantêm numa única frequência e coloca até 8 filtros estreitos, de cerca de 8 Hz cada.
Ele cobre de 50 Hz a 14 kHz. Abaixo de 280 Hz usa uma análise própria, mais precisa, para separar a microfonia grave das notas do baixo e da voz.
Notas cantadas ou tocadas que decaem naturalmente não viram filtro. Um apito que cresce 20 dB por segundo é cortado em cerca de 1,3 s.
Enquanto ainda sobrar apito na frequência de um filtro, ele continua aprofundando até a **Profundidade máxima**.

- **Sensibilidade:** comece em 50 %. Suba se algum apito escapar.
- **Profundidade máxima:** o corte máximo de cada filtro. Para tirar apito de uma gravação, use -30 dB.
- **Congelar filtros:** mantém os filtros atuais e para de procurar novos. Use depois de passar o som.
- **Zerar filtros** remove os filtros aprendidos. **Desligar** desliga o plugin e apaga os filtros.

**Na passagem de som:** abra os microfones aos poucos até perto da microfonia, deixe o plugin criar os filtros e então ligue **Congelar**.

## Sabiá MIDI Play: controlador MIDI automático

![Sabiá MIDI Play](docs/img/SabiaMidiPlay.png)

O Sabiá MIDI Play transforma em notas MIDI o que os outros plugins Sabiá do mesmo grupo estão ouvindo. Ele não analisa áudio: só lê o Sabiá Link, por isso gasta quase nada de processador. O áudio que entrar nele passa sem mudança.

**Montagem no REAPER**

1. No canal do teclado ou violão, coloque um **Sabiá Generation** no modo **Referência de notas** (para tocar o acorde).
2. Na voz principal, deixe o **Sabiá Tunes** com **Função = Voz principal** (para tocar a melodia).
3. Crie um canal novo e coloque, nesta ordem, o **Sabiá MIDI Play** e depois o instrumento virtual (Splice Instrument, Kontakt, ReaSynth...).
4. Use o mesmo **Grupo** (A, B, C ou D) em todos.

Para ouvir dois timbres juntos, crie outro canal com outro Sabiá MIDI Play e outro instrumento.

| Controle | O que faz |
|---|---|
| **Tocar** | Acorde do instrumento, Melodia da voz, ou Acorde + melodia. |
| **Grupo Link** | O mesmo grupo do Generation e do Tunes que ele deve seguir. |
| **Região** | Onde o acorde é tocado no teclado (C1 a C5; C4 = dó central, nota 60). |
| **Canal MIDI** | Canal das notas enviadas (1 a 16). |
| **Abertura do acorde** | Próxima (as notas ficam na mesma região e o acorde quase não pula na troca), Fechada, Aberta ou Só a fundamental. |
| **Oitava da melodia** | Desloca a melodia de -2 a +2 oitavas. |
| **Baixo** | Toca também a fundamental uma oitava abaixo. |
| **Velocidade** | Força das notas (1 a 127). |
| **Sustentar** | Quanto tempo o acorde continua soando quando o instrumento para ou o acorde fica incerto (0 a 4 s). |

Comportamento:

- Na troca de acorde, as notas em comum continuam soando, sem novo ataque.
- O acorde entra cerca de 0,2–0,3 s depois do músico (tempo de reconhecer o acorde). Funciona bem para pads e camadas de fundo. A melodia acompanha a voz com poucas dezenas de milissegundos de atraso.
- Depois de criado ou de duplicar a faixa, o plugin espera 1,5 s antes de enviar notas, para o instrumento seguinte terminar de carregar.
- Desligar o botão **Ligado** ou o bypass da DAW solta todas as notas.

O Pro Tools ainda não é suportado (precisa da versão AAX). Plugins de instrumento que travam ao serem duplicados podem ser rodados em processo separado no REAPER: botão direito no plugin → *Run as → Separate process*.

## Dicas para ao vivo

- Buffer da interface de áudio: 64 ou 128 amostras ou de acordo com sua capacidade de CPU.
- Notebook: ligue na tomada e use o plano de energia "Alto desempenho".
- Feche as janelas dos plugins durante o show. A interface só gasta processador quando está aberta.
- Use um grupo por banda ou por coro. Se houver duas bandas na mesma sessão, use grupos diferentes.

## Apoie

O Sabiá Live é desenvolvido de forma independente por Rubens Lutero da Silva, a partir de testes com músicos, cantores e coros.
Se ele ajuda no seu ministério, banda ou estúdio, você pode apoiar com um Pix. A chave está no botão **sobre** de qualquer plugin.

O nome vem do Sabiá-laranjeira (*Turdus rufiventris*), ave símbolo do Brasil.

## Licença

O Sabiá Live é **gratuito**, inclusive para uso **profissional e comercial**: shows, cultos, eventos, gravações, estúdios e produções pagas.
A condição é dar o crédito:

> **Sabiá Live, por Rubens Lutero da Silva**

Coloque o crédito onde houver créditos ou ficha técnica: encarte, descrição do vídeo, créditos do evento ou da produção.
O áudio que você produz com os plugins é seu, sem pagamento de royalties, aceitamos doações para manter o projeto.

Não é permitido vender, alugar ou redistribuir os plugins ou o instalador, nem modificá-los ou descompilá-los.
Para indicar o Sabiá Live a alguém, compartilhe o link desta página.

Texto completo: [LICENSE.md](LICENSE.md).

VST é marca registrada da Steinberg Media Technologies GmbH.
