# Langrify · Aprenda Rattle e AnTT na prática

[English](README.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md) · **Português do Brasil** · [Français](README.fr.md)

[Langrify](https://langrify.com/pt/?utm_source=github.com&utm_medium=referral&utm_campaign=langrify_guide) é uma plataforma independente para aprender a linguagem de programação Rattle e o AnTT. No navegador, você pode compilar e executar Rattle, verificar provas, comparar código com Rust e tirar dúvidas com um tutor de IA.

[Editor](https://langrify.com/pt/playground/) · [Laboratório](https://langrify.com/pt/lab/) · [18 exercícios selecionados de Rattle](EXAMPLES.pt-BR.md) · [Rattle e AnTT em 30 dias](LEARNING-PATH.pt-BR.md)

[Rattle e Rust lado a lado](RATTLE-VS-RUST.pt-BR.md) · [Desempenho do Rattle](BENCHMARKS.pt-BR.md) · [Perguntas frequentes sobre o Langrify](FAQ.pt-BR.md) · [Recursos de Rattle](RESOURCES.pt-BR.md)

## Por que uma função que sempre devolve 255 passa na prova do máximo?

Abra a [função de máximo](https://langrify.com/pt/playground/#ex=max-contract). As duas chamadas imprimem `7` e `200`. Agora abra a [versão com o contrato mais fraco](https://langrify.com/pt/#maximum). Para dois bytes de 0 a 255, esta condição exige apenas que o resultado seja maior ou igual a cada entrada.

```text
ensures { x ≤ result × y ≤ result }
```

Para `max(3, 7)`, tanto 7 quanto 255 satisfazem a condição. Mantenha `255` no corpo e substitua a cláusula inteira pela seguinte. Verifique a prova novamente.

```text
ensures {
    x ≤ result × y ≤ result ×
    (result ≡ x ⊎ result ≡ y)
}
```

Leia `×` como “e”, `⊎` como “ou” e `≡` como “igual a”. Agora o resultado precisa ser uma das entradas. Corrija o corpo com `if x < y { y } else { x }` e teste o empate `(5, 5)`.

## Do exemplo ao caderno

Na [balsa](https://langrify.com/pt/playground/#ex=ticket_contract), troque `age < 6` por `age <= 6`. Quanto paga quem acaba de completar seis anos? Peça uma dica ao tutor antes de ver a solução.

Baixe o arquivo original do [armário de encomendas](parcel-locker.pt-BR.ipynb) no GitHub e importe-o no [laboratório](https://langrify.com/pt/lab/). Execute uma célula de código por vez com **Shift + Enter**. A segunda falha de propósito. O que acontece com uma caixa de 30 cm?

## Do primeiro programa à prova

AnTT é um assistente de provas baseado na teoria dos tipos dependentes. Em Rattle, `requires` define o que o chamador precisa garantir e `ensures` descreve o que a função garante ao retornar.

[Início](https://langrify.com/pt/learn/#hello-world) · [Contratos](https://langrify.com/pt/learn/#contracts) · [30 experimentos](https://langrify.com/pt/learn/#experiments) · [Instalação local](https://langrify.com/pt/learn/#install) · [Guia de AnTT](https://langrify.com/pt/antt-cheat-sheet/) · [Seis casos de panic](https://langrify.com/pt/examples/#panic)

No experimento do máximo, Rattle verifica uma pós-condição antes da execução. O programa em Rust testa a mesma regra com asserções para cada par de bytes. [Rattle / Rust](https://langrify.com/pt/rattle-vs-rust/#maximum)

Uma prova só cobre as propriedades declaradas sob as hipóteses das ferramentas. Veja o [método de verificação](https://langrify.com/pt/methodology/). Evite dados confidenciais em perguntas ao tutor ou links compartilhados. [Privacidade](https://langrify.com/pt/info/privacy/)

Ler as aulas e consultar resultados gravados é gratuito. Execuções e verificações de provas em tempo real no Rattle consomem créditos pelo tempo de servidor, mesmo sem editar o exemplo. O tutor de IA cobra pelos tokens de entrada e saída. Veja os [créditos gratuitos e as tarifas](https://langrify.com/pt/pricing/).

---

Zuse desenvolveu o Langrify de forma independente. A Anthropic publica o Rattle e não endossa o Langrify. [Anthropic · Rattle](https://github.com/anthropics/rattle)
