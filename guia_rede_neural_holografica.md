# Como construir uma rede neural holográfica por interferência coerente

## 1. Objetivo

Construir uma rede neural óptica que processe imagens — inicialmente dígitos de 0 a 9 — usando propagação, difração, modulação de fase/amplitude e interferência da luz.

A ideia central é representar os dados e os parâmetros da rede em campos ópticos. A propagação da luz realiza transformações lineares em paralelo; detectores medem intensidades; um sistema de controle pode ajustar os parâmetros para reduzir os erros.

> **Importante:** holografia não substitui automaticamente todas as operações de uma rede neural. Um sistema óptico linear realiza transformações lineares e interferência dos campos. Para uma rede profunda com capacidade de classificação, é preciso incluir não linearidade, detecção/realimentação ou uma arquitetura híbrida óptico-eletrônica.

## 2. Arquitetura proposta

Fluxo funcional:

1. **Entrada de imagem:** imagem em escala de cinza, normalizada e redimensionada (por exemplo, 28 × 28 pixels).
2. **Codificação óptica:** converter pixels em amplitude, fase ou ambas, formando um campo complexo.
3. **Modulador espacial de luz (SLM):** aplicar uma máscara espacial que represente parâmetros treináveis.
4. **Propagação óptica:** usar lentes e espaço livre para produzir difração e mistura espacial.
5. **Camadas ópticas adicionais:** repetir modulação e propagação para formar uma rede multicamada.
6. **Detecção:** medir a intensidade em regiões de saída associadas às classes 0–9.
7. **Decisão:** normalizar as respostas e escolher a classe com maior evidência.
8. **Treinamento:** comparar a saída com o rótulo correto e atualizar as máscaras ópticas.

## 3. Como os cálculos são realizados

### Representação do campo

Um campo óptico monocromático pode ser representado por:

\[
E(x,y)=A(x,y)e^{i\phi(x,y)}
\]

- `A(x,y)`: amplitude;
- `φ(x,y)`: fase;
- `i`: unidade imaginária.

### Soma por interferência

Quando campos coerentes se sobrepõem, seus campos complexos somam:

\[
E_{\mathrm{total}}(x,y)=\sum_j E_j(x,y)
\]

A intensidade medida por um detector é:

\[
I(x,y)=|E_{\mathrm{total}}(x,y)|^2
\]

Atenção: o detector mede intensidade, não diretamente amplitude e fase. A fase precisa ser codificada, preservada ou recuperada conforme a arquitetura.

### Pesos e multiplicações

Uma máscara de amplitude/fase pode multiplicar ponto a ponto o campo incidente:

\[
E'(x,y)=M(x,y)E(x,y)
\]

com:

\[
M(x,y)=a(x,y)e^{i\theta(x,y)}
\]

A máscara representa parâmetros ajustáveis. Lentes e propagação livre implementam transformações lineares adicionais. Uma multiplicação matricial geral não aparece automaticamente: a geometria, a codificação e a sequência de máscaras/propagações devem ser projetadas para realizar a transformação desejada.

### Propagação

Para uma primeira simulação, use a propagação de Fresnel ou a propagação angular-spectrum. Uma lente ideal no regime paraxial pode realizar uma transformada de Fourier no plano focal. A escolha depende da distância, comprimento de onda, tamanho dos pixels e abertura do sistema.

## 4. Componentes de um protótipo físico

| Componente | Papel |
|---|---|
| Laser coerente e estável | Fonte luminosa |
| Filtros e expansor de feixe | Preparar e uniformizar a iluminação |
| SLM de fase ou amplitude | Exibir máscaras e codificar dados |
| Lentes | Focalizar e implementar transformações de Fourier |
| Suportes e trilhos ópticos | Alinhar e estabilizar o sistema |
| Câmera ou fotodetectores | Medir padrões/intensidades de saída |
| Computador/controlador | Preparar entradas, controlar SLM e treinar parâmetros |

Comece em uma bancada de baixa potência, com proteção ocular adequada ao comprimento de onda e à classe do laser. Evite olhar diretamente para o feixe ou para reflexões especulares. Selecione componentes compatíveis com o comprimento de onda e siga as normas de segurança do laboratório.

## 5. Treinamento da rede

Uma função de perda compara as respostas dos detectores com a classe correta. Por exemplo, pode-se usar entropia cruzada após converter as intensidades em probabilidades.

O ajuste dos parâmetros pode usar gradiente descendente:

\[
\theta_{\mathrm{novo}}=\theta_{\mathrm{antigo}}-
\eta\frac{\partial L}{\partial\theta}
\]

`θ` representa fases/amplitudes ajustáveis, `L` é a perda e `η` é a taxa de aprendizado.

Há três caminhos de treinamento:

- **Digital:** simular a óptica e calcular gradientes no computador; depois carregar as máscaras no SLM.
- **Híbrido:** executar a propagação fisicamente e calcular atualizações no computador.
- **Óptico:** obter gradientes ou atualizações por medições ópticas, uma abordagem mais avançada e dependente do projeto.

Para começar, o treinamento digital com validação física posterior é o caminho mais simples e controlável.

## 6. Plano de desenvolvimento em etapas

### Etapa 1 — Simulação física básica

- Representar a imagem como campo complexo 2D.
- Implementar propagação de Fresnel ou angular-spectrum.
- Implementar máscaras de fase e amplitude.
- Visualizar amplitude, fase e intensidade em cada plano.
- Testar interferência com duas ou mais ondas.

### Etapa 2 — Classificador de dígitos

- Usar MNIST (imagens 28 × 28 de dígitos manuscritos).
- Criar uma rede de uma ou mais camadas difrativas.
- Definir dez regiões de detecção, uma por dígito.
- Treinar as máscaras para maximizar a resposta do detector correto.
- Medir acurácia em dados de teste nunca usados no treinamento.

### Etapa 3 — Modelo híbrido

- Conectar SLM, laser, lentes e câmera.
- Calibrar a resposta do SLM e a geometria da câmera.
- Exibir máscaras treinadas.
- Capturar padrões de saída e comparar com a simulação.
- Compensar desalinhamento, ruído, variações de iluminação e imperfeições ópticas.

### Etapa 4 — Aprimoramento

- Adicionar camadas ópticas.
- Estudar mecanismos de não linearidade ou realimentação.
- Comparar codificação em amplitude, fase e amplitude-fase.
- Avaliar robustez a ruído, desfoco e variações de comprimento de onda.
- Comparar desempenho, consumo, latência e custo com uma implementação digital equivalente.

## 7. O que medir

- Acurácia de classificação por dígito.
- Matriz de confusão (quais números são confundidos).
- Intensidade no detector correto versus detectores incorretos.
- Sensibilidade a ruído, desalinhamento e perda de coerência.
- Latência total, incluindo câmera, SLM e controle.
- Consumo energético do sistema completo, não apenas da propagação óptica.

## 8. Limitações e cuidados conceituais

1. **Interferência soma campos:** a intensidade é o módulo quadrado dessa soma.
2. **Óptica linear não basta:** sem não linearidade ou realimentação, várias camadas lineares equivalem a uma única transformação linear.
3. **Detector perde fase:** a medição de intensidade não fornece, por si só, o campo complexo completo.
4. **Pesos físicos são limitados:** resolução, faixa de fase, perdas e tamanho dos pixels do SLM afetam a precisão.
5. **Treinar não é trivial:** o gradiente precisa considerar a física real e as limitações dos componentes.
6. **O sistema completo é híbrido:** laser, SLM e propagação podem fazer o processamento óptico, mas câmera, controle e treinamento frequentemente continuam eletrônicos.

## 9. Primeiro protótipo recomendado

O primeiro objetivo realista é uma **rede difrativa óptica de classificação de dígitos MNIST**, inicialmente simulada no computador:

- Entrada: imagem MNIST 28 × 28.
- Codificação: amplitude ou fase.
- Camadas: 2 a 3 máscaras difrativas treináveis, separadas por distâncias de propagação.
- Saída: dez regiões de detecção.
- Treinamento: gradiente descendente em simulação diferenciável.
- Avaliação: acurácia e matriz de confusão no conjunto de teste.

Depois de validar a simulação, implemente uma única camada em bancada para comparar os resultados medidos com os previstos.

## 10. Referências para estudo

Pesquise a literatura pelos termos:

- *Diffractive deep neural networks (D2NN)*
- *All-optical machine learning*
- *Optical neural networks*
- *Coherent optical computing*
- *Fourier optics*
- *Fresnel diffraction*
- *Angular spectrum method*
- *Spatial light modulator (SLM)*
- *MNIST handwritten digit dataset*

Esses tópicos fornecem a base matemática, física e experimental para transformar a ideia em um projeto reproduzível.

---

**Resumo em uma frase:** codifique a imagem em um campo luminoso, module esse campo com máscaras ópticas treináveis, deixe a difração e a interferência realizarem as transformações lineares, detecte as intensidades nas dez saídas e ajuste as máscaras por treinamento até que o detector correspondente ao dígito correto responda mais fortemente.
