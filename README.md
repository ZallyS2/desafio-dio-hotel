<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:8A2BE2,100:DA70D6&height=170&section=header&text=Sistema%20de%20Hospedagem%20%F0%9F%8F%A8&fontSize=38&fontColor=ffffff&animation=fadeIn&fontAlignY=38" width="100%" alt="Sistema de Hospedagem 🏨" />

### Desafio de projeto da DIO.

<img src="https://img.shields.io/badge/C%23-8A2BE2?style=for-the-badge&logo=sharp&logoColor=white" alt="C#" /> <img src="https://img.shields.io/badge/.NET-5C2D91?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET" /> <img src="https://img.shields.io/badge/DIO-8A2BE2?style=for-the-badge" alt="DIO" />

</div>

## 📖 Sobre o projeto

Este repositório contém a solução do **Desafio de Projeto "Sistema de Hospedagem"** desenvolvido por mim, **Laila Zappiello**, durante o Bootcamp de C#/.NET oferecido pela [DIO - Digital Innovation One](https://www.dio.me).  
O objetivo é implementar um sistema simples de reserva de suítes e cadastro de hóspedes, praticando conceitos fundamentais de programação orientada a objetos em C#.

## 📌 Descrição do Projeto

O sistema permite:

- Cadastrar uma suíte com capacidade e valor da diária.
- Cadastrar hóspedes, respeitando o limite de capacidade da suíte.
- Consultar a quantidade de hóspedes cadastrados.
- Calcular o valor total da diária, com **desconto de 10%** para reservas iguais ou superiores a 10 dias.

## 🧠 Habilidades Praticadas

- **Programação Orientada a Objetos (POO)**
- **Encapsulamento e propriedades**
- **Uso de listas (`List<T>`)**
- **Validação de dados**
- **Tratamento de exceções**
- **Cálculos condicionais**

## 🛠️ Tecnologias Utilizadas

- **C#**
- **.NET SDK**
- **Visual Studio Code**
- **Git & GitHub**
- **Terminal/Console**

## 📂 Estrutura do Projeto

- **Models/**
  - `Pessoa.cs` → Representa um hóspede.
  - `Suite.cs` → Representa uma suíte com capacidade e valor da diária.
  - `Reserva.cs` → Controla as reservas, quantidade de hóspedes e cálculo da diária.
- **Program.cs** → Ponto de entrada da aplicação.

## 📷 Exemplo de Uso

```csharp
// Cria a suíte
Suite suite = new Suite(tipoSuite: "Premium", capacidade: 3, valorDiaria: 100m);

// Cria a reserva
Reserva reserva = new Reserva(diasReservados: 12);
reserva.CadastrarSuite(suite);

// Cadastra hóspedes
reserva.CadastrarHospedes(new List<Pessoa> {
    new Pessoa("Laila", "Zappiello"),
    new Pessoa("Ana", "Silva")
});

// Exibe informações
Console.WriteLine($"Hóspedes: {reserva.ObterQuantidadeHospedes()}");
Console.WriteLine($"Valor total: {reserva.CalcularValorDiaria():C}");
```

## 💜 Projeto feito por Zally

<img align="right" alt="Zally" width="150" src="https://github.com/ZallyS2/Images/blob/main/zally.png?raw=true">
  <a href="https://www.instagram.com/zappiello.o/"><img src="https://img.shields.io/badge/-Instagram-%23E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Instagram" /></a>
    <a href="mailto:lailazappiello90@gmail.com"><img src="https://img.shields.io/badge/Gmail-333333?style=for-the-badge&logo=gmail&logoColor=red" alt="Gmail" /></a>
    <a href="https://wa.me/5511981642627"><img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" /></a>
    <a href="https://www.linkedin.com/in/laila-zappiello/" target="_blank"><img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>

<br><br><br><br>
<br><br><br><br>

<p align="center">
  🌌 <strong>"May the Force be with you."</strong> – Star Wars
</p>
<p align="center">
<img src="https://github.com/ZallyS2/Images/blob/main/Jedi%20grogu%F0%9F%92%9A.jpeg?raw=true" width="250px" alt="Grogu" />
</p>
