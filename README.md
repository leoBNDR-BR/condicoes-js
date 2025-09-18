1. Definindo a função
function calcular() {


Cria uma função chamada calcular, que só roda quando for chamada (por exemplo, ao clicar em um botão).

2. Selecionando elementos do HTML com querySelector
var txtvel = window.document.querySelector('input#txtvel')
var res = window.document.querySelector('div#res')


querySelector('input#txtvel') → pega o input com id="txtvel" (onde o usuário digita a velocidade).

querySelector('div#res') → pega a div com id="res" (onde o resultado será mostrado).

Ambos são armazenados em variáveis (txtvel e res).

3. Pegando o valor digitado e transformando em número
var vel = Number(txtvel.value)


txtvel.value → pega o que foi digitado no input (vem como texto/string).

Number(...) → converte esse valor para número.

Exemplo: "80" (texto) → 80 (número).

4. Exibindo a velocidade digitada
res.innerHTML = `<p>Sua velocidade é de <strong>${vel} Km/h</strong></p>`


res.innerHTML → altera o conteúdo HTML dentro da div#res.

O texto mostra a velocidade digitada usando template string ( ${vel} ).

5. Estrutura condicional (if/else)
if (vel > 60) { 
    res.innerHTML += '<p>Você ultrapassou a velocidade permitida. <strong>MULTADO!</strong></p>'
} else {
    res.innerHTML += '<p>Você está dentro da velocidade permitida.</p>'
}


if (vel > 60) → testa se a velocidade é maior que 60.

+= → adiciona conteúdo ao que já existe na div.

Se for maior que 60 → mostra mensagem de multa.

Caso contrário → mostra mensagem de que está dentro do limite.

6. Mensagem final (sempre exibida)
res.innerHTML += '<p>Dirija sempre usando cinto de segurança!</p>'


Essa linha roda independente da condição.

Sempre adiciona a mensagem final de segurança.

🚦 Fluxo completo:

Usuário digita uma velocidade no input.

Código pega o valor (txtvel.value) e transforma em número (Number(...)).

Exibe a velocidade informada (res.innerHTML).

Testa a condição (if (vel > 60)).

Se passou do limite → mostra mensagem de multa.

Senão → mostra mensagem de que está dentro do limite.

Sempre adiciona a frase de segurança no final.
