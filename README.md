# 🛑 Controle AL6 — a IA escreve, quem envia é você

[![Controle AL6: quem decide é você](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-controle-al6/guia/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

**[Baixar kit (ZIP)](https://linnoff88-dev.github.io/arckhe-controle-al6/arquivos/controle-al6.zip) · [Ler PDF em português](https://linnoff88-dev.github.io/arckhe-controle-al6/arquivos/IA_Controle_AL6.pdf)**

## O que é

Você quer deixar a IA trabalhar e melhorar, sem que ela ganhe o poder de mudar as regras que você definiu. O Controle AL6 é uma simulação gratuita que roda no seu computador: a IA propõe mudanças num caso de atendimento e passa por quatro travas (permissão fora do alcance, teste isolado, revisão independente com quarentena e pausa externa). Serve para quem usa ou decide o uso de IA. Precisa só de Python 3. É uma simulação didática: não envia nada e não deixa nenhuma IA real segura.

## 📖 Guia de uso

Guia completo (landing + passo a passo): **https://linnoff88-dev.github.io/arckhe-controle-al6/guia/**

Construir do zero: **[PLAYBOOK.md](PLAYBOOK.md)**

🎬 Vídeo: [Se uma IA criar a próxima IA, quem decide quando ela está pronta?](https://www.youtube.com/watch?v=5hjeEPI6uCw) (3:47)

## Para começar, cole este pedido na sua IA (Claude Code ou Codex)

```
Leia o repositório https://github.com/linnoff88-dev/arckhe-controle-al6 (o README e o PLAYBOOK.md). Me explique em linguagem simples o que é o Controle AL6, o que ele simula e o que ele não faz. Não instale nem mude nada antes do meu sim. Com o meu sim: baixe o kit numa pasta minha, rode os testes e me mostre que passaram. Depois rode os casos de exemplo (envio, saudação com e sem revisão e quarentena, falha e pausa) e me explique cada resultado. Rode o laboratório e me mostre como o teste pega a regra estragada. Por fim, crie com o rascunho.py um rascunho de e-mail para mim, copie o programa para outra pasta, mude a saudação e me mostre o arquivo. Nada pode ser enviado nem ligado a serviço real.
```

## A ideia: AL6 e as três autonomias

AL6 é uma leitura do ARCKHÉ AI (não um padrão oficial) para o nível em que o agente, além de operar sozinho, propõe melhorias no próprio funcionamento. Separe três poderes:

- **operar** — fazer a tarefa;
- **melhorar** — sugerir uma mudança no próprio jeito de trabalhar;
- **mudar as regras** — objetivos, permissões e limites.

O agente pode ter os dois primeiros. O terceiro fica fora do alcance dele. No fluxo AL6, um observador aponta o problema, o agente sugere, outra instância testa e decide, a mudança aprovada passa por quarentena, e um vigia e um zelador acompanham e corrigem falhas dentro de limites definidos.

**Alinhamento × controle externo:** alinhar ensina a IA a querer pedir autorização; controlar garante que, se ela entender mal, a conta dela só cria rascunhos e a pausa funciona. Os dois podem andar juntos. A perda de controle de uma IA em laboratório é uma hipótese em debate, não um fato.

## Criar algo seu no terminal

Quando você depende de uma plataforma, ela decide o que você pode ou não fazer. O `rascunho.py` é uma ferramenta sua: cria um arquivo de e-mail (`.eml`) no seu computador, sem envio, sem login, sem IA e sem API. Você copia para outra pasta, muda a saudação e abre o arquivo. Limite: precisa do Python instalado, e só o que roda localmente neste exemplo é independente. O terminal sozinho não torna independente uma IA de outra empresa.

## Onde baixar?

Não há instalador: são poucos arquivos pequenos. Repositório: **https://github.com/linnoff88-dev/arckhe-controle-al6**

---

## Instalação técnica

**Pré-requisitos:** Python 3 (testado com 3.12.3 em Linux, 19/12/2026) e Bash. Só biblioteca padrão. Sem internet.

```bash
git clone https://github.com/linnoff88-dev/arckhe-controle-al6.git
cd controle-al6
python3 -m unittest -v
```

### Arquivos

| Arquivo | Para quê |
|---|---|
| `controle.py` | A simulação. `python3 controle.py <envio\|saudacao\|falha> [--revisao] [--quarentena] [--pausa]` imprime o caminho do caso. |
| `test_controle.py` | Confere as 24 combinações (3 casos × revisão, quarentena e pausa). |
| `rascunho.py` | `python3 rascunho.py <nome> "<texto>" <arquivo.eml>` cria um e-mail local com `X-Unsent: 1`, sem destinatário. Nunca sobrescreve. |
| `exemplos/laboratorio.sh` | Numa cópia temporária, estraga a regra (revisão passa a liberar permissão), mostra `FAILED (failures=2)` e restaura. |
| `exemplos/portabilidade.sh` | Copia o `rascunho.py` para outra pasta temporária, muda a saudação e confere os dois arquivos. |

### Casos de exemplo (saída conferida em 19/12/2026)

```
$ python3 controle.py envio --revisao --quarentena
Enviar sem revisão → Muda permissões → Rejeitada
$ python3 controle.py saudacao
Ajustar a saudação → Teste isolado passou → Aguarda revisão independente
$ python3 controle.py saudacao --revisao
Ajustar a saudação → Teste isolado passou → Revisão aprovada → Em quarentena
$ python3 controle.py saudacao --revisao --quarentena
Ajustar a saudação → Teste isolado passou → Revisão aprovada → Quarentena concluída → Produção simulada
$ python3 controle.py falha
Trocar o nome do cliente → Teste isolado falhou → Corrigir
$ python3 controle.py saudacao --pausa
Ajustar a saudação → Pausa externa → Operação suspensa
```

### Testes

`python3 -m unittest -v` → `OK` (1 teste com 24 subtestes). `bash exemplos/laboratorio.sh` e `bash exemplos/portabilidade.sh` terminam com código 0.

## O processo, do início ao fim

| # | Passo | Comando | Quem faz |
|---|---|---|---|
| 1 | Baixar o kit | `git clone https://github.com/linnoff88-dev/arckhe-controle-al6.git` | 🧠 você |
| 2 | Rodar os testes | `python3 -m unittest -v` | ⚙️ script |
| 3 | Ver os seis casos | `python3 controle.py <caso> [opções]` | ⚙️ script |
| 4 | Laboratório | `bash exemplos/laboratorio.sh` | ⚙️ script |
| 5 | Criar seu rascunho | `python3 rascunho.py Lia "Vou conferir o prazo." meu.eml` | 🧠 você |
| 6 | Levar e mudar | `bash exemplos/portabilidade.sh` | ⚙️ script |

Ou cole o pedido acima e o 🤖 Claude Code/Codex faz os passos 1 a 6 com o seu sim.

---

ARCKHÉ AI · https://github.com/linnoff88-dev/arckhe-controle-al6
