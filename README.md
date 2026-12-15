# Toques de Berimbau

Simulador de toques de berimbau com sons reais, feito para ouvir, ver e praticar os ritmos da roda.

**Acesse:** https://ederdandan.github.io/toques-berimbau/

**Versão atual:** 2.1.1 (visível na tela de Ajustes do app)

## O que tem

- **13 toques de capoeira**: Angola, São Bento Pequeno, São Bento Grande de Angola, São Bento Grande da Regional, Benguela, Banguela, Cavalaria, Santa Maria, Idalina, Amazonas, Iúna, Miudinho e Samango
- **Loop contínuo sincronizado com o desenho**: cada quadradinho acende no instante em que a batida soa
- **Sons reais embutidos** (tch, dom e dim), sem depender de internet depois de abrir
- **Troca de toque sem parar o loop**, com velocidade sugerida para cada ritmo
- **Ajuste de tom** de −6 a +6 semitons, simulando o instrumento mais grave ou mais agudo (mexe só no dom e no dim; tch e caxixi ficam naturais)
- **Pads** para ouvir os três sons isolados
- **Acompanhamento da roda** com som original gravado: atabaque, pandeiros (0 a 3), reco-reco e agogô nos padrões da bateria de Angola, com volumes separados do berimbau e do acompanhamento
- **Ajudas para aprender** (na tela Tocar): contagem inicial, acento no primeiro tempo, modo lento, repetir só um ciclo e mostrar o próximo passo
- **História** do berimbau, dos toques e dos ritmos populares, com fontes
- **Montar o meu**: paleta de sons, adicionar/remover passos, copiar um toque existente, limpar, salvar a sequência no aparelho e copiar em texto
- Busca, favoritos, fonte ajustável de 85% a 130% (A−/A+ em Ajustes) e funcionamento como **PWA instalável e offline**
- **Navegação por telas** (Tocar, Toques, Montar, História e Ajustes) na barra inferior, sem player grudado nem rolagem estranha
- **6 temas visuais**: Terra, Noite da Roda, Areia Clara, Verde Mata, Fogo e Mar (a escolha fica salva no aparelho)
- **Tela de Ajustes**: versão do app, tema visual, tamanho da fonte, tom padrão, limpar favoritos/sequência salva, restaurar padrões e botão para buscar atualização limpando o cache

## Notação

| Símbolo | Som | Como sai |
| --- | --- | --- |
| + | tch | chiado, dobrão encostando de leve no arame |
| ● | dom | grave solto, dobrão afastado |
| ○ | dim | agudo preso, dobrão pressionado no arame |
| – | pausa | silêncio |

## Estatísticas de uso

O app usa [GoatCounter](https://toques-berimbau.goatcounter.com) para contagem anônima de visitas e uso dos recursos, sem cookies e sem dados pessoais. Além das visitas por tela (`/tocar`, `/toques`, `/montar`, `/historia`, `/ajustes`), são registrados eventos como `play-toque-<toque>`, `selecionar-toque-<toque>`, `pad-tch/dom/dim`, `tema-<tema>`, `pratica-<ajuda>-ligado/desligado`, `montar-salvar` e `buscar-toque` (sem enviar o termo digitado).

## Aviso importante

As sequências estão na forma comum de aprendizado, algumas simplificadas (a Iúna, por exemplo, vai só com a frase inicial). Os toques têm variações conforme o mestre e a escola — quem toca berimbau deve validar cada sequência antes de usar como referência de ensino.

## Créditos dos sons

- Berimbau: [Paulo Gonçalves](https://freesound.org/people/Paulo_Gon%C3%A7alves/sounds/177004/), via Freesound — licença CC BY 4.0
- Caxixi e atabaque: [REVERBERA](https://freesound.org/people/REVERBERA/sounds/850982/), via Freesound — licença CC0
- Pandeiro: Paulo Gonçalves, via Freesound — licença CC BY 4.0
- Reco-reco: andrescompovigo, via Freesound — licença CC0
- Agogô: pjcohen, via Freesound — licença CC BY 4.0

## Como rodar localmente

É um arquivo único, sem build e sem dependências. Basta abrir o `index.html` no navegador, ou servir a pasta:

```bash
python3 -m http.server 8000
# depois abra http://localhost:8000
```
