# 1. Engenharia de Requisitos

> As estações de trem freqüentemente fornecem máquinas de vender bilhetes que imprimem
um bilhete quando um cliente insere a quantia correta para pagar a passagem. As
máquinas mantêm uma soma total da quantidade de dinheiro que coletou durante toda
sua operação.

## 1.1 Catálogo dos Atores
| Ator | Descrição | 
| ---- | --------- | 
| Cliente | Usuário da máquina de vender bilhetes. | 

 
# 1.2 Diagrama dos Casos de Uso
![caso-de-uso](
![image](https://user-images.githubusercontent.com/13428676/192072777-f243371a-eb92-4695-bde3-6e7ece0c1e7c.png)
)

# 1.3 Especificação dos Casos de Uso
### 1.3.1 CSU01 – Inserir dinheiro

| Identificador | CSU01 | 
|---|---|
| Nome | Inserir dinheiro | 
| Atores | Cliente | 
| Sumário| Uma quantia de dinheiro é inserida na máquina. É importante ressaltar que essa quantia sempre é representada por uma única nota de papel-moeda | 
| Complexidade | Médio | 
| Regras de Negócio | N/D | 
| Pré-condições | N/D | 
| Pós-condição | O valor inserido é adicionado ao saldo total disponível. | 
| Pontos de Inclusão | N/D | 
| Pontos de Extensão | N/D | 

### 1.3.2 CSU02 – Solicitar bilhete

| Identificador | CSU02 | 
|---|---|
| Nome | Solicitar bilhete | 
| Atores | Cliente | 
| Sumário| Um único bilhete de transporte é impresso. | 
| Complexidade | Fácil | 
| Regras de Negócio | N/D | 
| Pré-condições | N/D | 
| Pós-condição | Um bilhete é impresso e seu valor é debitado do saldo disponível | 
| Pontos de Inclusão | N/D | 
| Pontos de Extensão | N/D | 

### 1.3.3 CSU03 – Solicitar troco

| Identificador | CSU03 | 
|---|---|
| Nome | Solicitar troco | 
| Atores | Cliente | 
| Sumário| O troco é devolvido. Vale ressaltar que o troco também é em nota de papel-moeda. | 
| Complexidade | Fácil | 
| Regras de Negócio | N/D | 
| Pré-condições | N/D | 
| Pós-condição | O valor em nota de papel-moeda é devolvido e o saldo disponível é zerado. | 
| Pontos de Inclusão | N/D | 
| Pontos de Extensão | N/D | 

# 1.4 Protótipos
![prototipo](![image](https://user-images.githubusercontent.com/13428676/192072802-476abfe5-ce6e-4599-a0b6-e99cefef3dcd.png))

# 2. Projeto Orientado a Objetos
## 2.1 Diagrama de Classes Principal
![diagrama-classes](
![image](https://user-images.githubusercontent.com/13428676/192072821-b8680010-4198-4fba-9c2d-402ce2b97650.png)
)

## 2.2 Diagrama de classes de integração
![classes-interacao](
![image](https://user-images.githubusercontent.com/13428676/192072832-964bab40-16dd-44d9-aea1-88c9845b1ec5.png)
)

## 2.3 Diagrama de sequência - Inserir dinheiro
![sequencia-inserir-dinheiro](![image](https://user-images.githubusercontent.com/13428676/192072864-f8319ba6-0749-40e1-a8ad-db30039c3c95.png))

## 2.4 Diagrama de sequência - Solicitar bilhete
![sequencia-solicitar-bilhete](![image](https://user-images.githubusercontent.com/13428676/192072868-56d06a57-24a1-4258-96aa-bab9aa11d300.png))

## 2.5 Diagrama de sequência - Solicitar troco
![sequencia-solicitar-troco](![image](https://user-images.githubusercontent.com/13428676/192072879-482ffd5d-1c86-4fef-b610-1ea61895a311.png))


***

_É importante salientar que estes diagramas representam apenas o fluxo principal dos casos
de uso._