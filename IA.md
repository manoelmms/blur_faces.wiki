# A Inteligência Artificial
A inteligência artificial usada é chamada de [face_recognition](https://github.com/ageitgey/face_recognition), em que usa um método chamado ["Histograma de Gradientes Orientados"](https://en.wikipedia.org/wiki/Histogram_of_oriented_gradients) ou HOG para identificar a face de uma pessoa e sua posição na foto.

## O HOG
- De forma simplificada, para encontrar um rosto de uma pessoa, ele primeiramente converte a imagem em preto em branco:

> <img src="https://user-images.githubusercontent.com/69607669/177667156-d76e04ff-ba00-4de4-a03f-3238e24f27ab.jpeg" width="250">

- Logo após ele calcula para cada pixel da foto a tonalidade e compara com os pixels ao redor, gerando um vetor que aponta para a direção em que está os pixels mais escuros (Gradiente):

> <img src="https://user-images.githubusercontent.com/69607669/177667621-1000a533-8d43-43d4-a954-abe2e3b0f372.gif" width="380">

- Após fazer isso, ele seleciona um bloco de 16x16 pixels com o gradiente predominante e analisa a imagem resultante:

> <img src="https://user-images.githubusercontent.com/69607669/177667750-0c9a1358-d810-401f-a166-a06393511bf8.gif" width="380">

- Assim, a partir desta imagem, podemos ver que o formato do rosto é visível e o algoritmo compara com o padrão encontrado de várias fotos e determina se é uma face ou não:

> <img src="https://user-images.githubusercontent.com/69607669/177667761-94352f26-d7c2-48a2-9aa4-8846f2b370e8.png" width="500">

Para mais informações veja o [artigo](https://medium.com/@ageitgey/machine-learning-is-fun-part-4-modern-face-recognition-with-deep-learning-c3cffc121d78) do autor do face_recognition

## O face_recognition
Por ser uma biblioteca já muito bem implementada e com uma IA já treinada, sem necessidade de fazer escolher um banco de dados e ensinar a IA a reconhecer um rosto, ela foi escolhida para fazer parte deste projeto

Nesse contexto apenas usamos a função face_locations(imagem, number_of_times_to_upsample), em que abrimos uma imagem pela função load_image_file(filename) e retorna uma lista da posição, em pixel, do rosto encontrado em quatro pontos, que formam um quadrilátero. Porém o number_of_times_to_upsample é uma forma de estipular quanto a imagem irá sofrer um upsample(aumentar o tamanho da imagem) para encontrar rostos menores na imagem, porém quanto maior a imagem, mais o algoritmo terá de calcular para percorrer toda foto para encontrar um rosto.

Depois de analisar, foi verificado que um valor muito alto não é benéfico, pois demora muito e não encontra tantos rostos a mais. Por isso, o recomendado é manter o valor à 0, caso a velocidade seja prioridade, ou um valor até 2, caso precisão seja prioridade.


