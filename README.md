# 🏨 Desafio - Sistema de Hospedagem (C#) - DIO

Este repositório contém a solução do **Desafio de Projeto "Sistema de Hospedagem"** desenvolvido por mim, **Laila Zappiello**, durante o Bootcamp de C#/.NET oferecido pela [DIO - Digital Innovation One](https://www.dio.me).  
O objetivo é implementar um sistema simples de reserva de suítes e cadastro de hóspedes, praticando conceitos fundamentais de programação orientada a objetos em C#.

---

## 👩‍💻 Sobre mim

Tenho 18 anos, sou estudante de Jogos Digitais e apaixonada por tecnologia.  
Escolhi a linguagem C# e a plataforma .NET por sua versatilidade e potência, tanto para o desenvolvimento backend quanto para jogos e aplicações desktop.

---

## 📌 Descrição do Projeto

O sistema permite:

- Cadastrar uma suíte com capacidade e valor da diária.
- Cadastrar hóspedes, respeitando o limite de capacidade da suíte.
- Consultar a quantidade de hóspedes cadastrados.
- Calcular o valor total da diária, com **desconto de 10%** para reservas iguais ou superiores a 10 dias.

---

## 🧠 Habilidades Praticadas

- **Programação Orientada a Objetos (POO)**
- **Encapsulamento e propriedades**
- **Uso de listas (`List<T>`)**
- **Validação de dados**
- **Tratamento de exceções**
- **Cálculos condicionais**

---

## 🛠️ Tecnologias Utilizadas

- **C#**
- **.NET SDK**
- **Visual Studio Code**
- **Git & GitHub**
- **Terminal/Console**

---

## 📂 Estrutura do Projeto

- **Models/**
  - `Pessoa.cs` → Representa um hóspede.
  - `Suite.cs` → Representa uma suíte com capacidade e valor da diária.
  - `Reserva.cs` → Controla as reservas, quantidade de hóspedes e cálculo da diária.
- **Program.cs** → Ponto de entrada da aplicação.

---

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

## 💜 Projeto feito por Zallih

<img align="right" alt="zallih" width="150" src="https://github.com/zallih/Images/blob/main/zally.png?raw=true">
  <a href="https://www.instagram.com/zzappiello.o/"><img src="https://img.shields.io/badge/-Instagram-%23E4405F?style=for-the-badge&logo=instagram&logoColor=white" /></a>
    <a href="mailto:lailazappiello90@gmail.com"><img src="https://img.shields.io/badge/Gmail-333333?style=for-the-badge&logo=gmail&logoColor=red" /></a>
    <a href="https://wa.me/5511981642627"><img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" /></a>
    <a href="https://www.linkedin.com/in/laila-zappiello/" target="_blank"><img src="https://img.shields.io/badge/-LinkedIn-%230077B5?style=for-the-badge&logo=linkedin&logoColor=white" target="_blank"></a>

<br><br><br><br>
<br><br><br><br>

<p align="center">
  🌌 <strong>"May the Force be with you."</strong> – Star Wars
</p>
<p align="center">
<img src="https://github.com/zallih/Images/blob/main/Jedi%20grogu%F0%9F%92%9A.jpeg?raw=true" width="250px" />
</p>
