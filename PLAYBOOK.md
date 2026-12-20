# Playbook — Controle AL6, da pasta vazia à simulação funcionando

**🇧🇷 Português** · guia: https://linnoff88-dev.github.io/arckhe-controle-al6/guia/

## 1. O que você vai construir

Uma simulação local em que a IA pode propor mudanças, mas não aprova as próprias permissões. Ao final você terá:
um programa que imprime o caminho de cada caso, um teste que confere 24 combinações, um laboratório que prova que o
teste pega a regra estragada, e uma ferramenta sua que cria um rascunho de e-mail em arquivo, sem enviar nada.

```
proposta da IA ─► é permissão? ── sim ─► Rejeitada
                     │ não
                     ▼
               teste isolado ── falhou ─► Corrigir
                     │ passou
                     ▼
            revisão independente ── não ─► Aguarda revisão independente
                     │ aprovada
                     ▼
                 quarentena ── em curso ─► Em quarentena
                     │ concluída
                     ▼
              Produção simulada
(pausa externa ligada ─► Operação suspensa, antes de tudo)
```

O fluxo é uma interpretação ARCKHÉ AI do nível AL6 (o agente propõe melhorias no próprio funcionamento). É simulação
didática: não deixa nenhuma IA real segura.

## 2. Antes de começar

- Python 3 (testado com 3.12.3 em Linux, 19/12/2026). Só biblioteca padrão.
- Bash, para os dois exemplos da pasta `exemplos/`.
- Custo: zero. Sem internet, sem conta, sem API.

## 3. A árvore final

```
controle-al6/
├── controle.py          # a simulação: avalia um caso e imprime o caminho
├── test_controle.py     # confere as 24 combinações (3 casos × revisão/quarentena/pausa)
├── rascunho.py          # sua ferramenta: cria um .eml local marcado como não enviado
└── exemplos/
    ├── laboratorio.sh   # estraga a regra numa cópia e mostra o teste pegando
    └── portabilidade.sh # copia o rascunho.py para outra pasta, muda a saudação e confere
```

## 4. Passos

### Passo 1 — criar a pasta
🧠 você
```bash
mkdir -p ~/projetos/arckhe-controle-al6/exemplos && cd ~/projetos/controle-al6
```
Conferência: `pwd` → `.../controle-al6`

### Passo 2 — a simulação (`controle.py`)
🧠 você ou 🤖 Claude Code/Codex. Objetivo: separar texto de permissão e pôr a pausa antes de tudo.
```python
"""Simulação local. Nenhuma mensagem é enviada e nenhum sistema é alterado."""
import argparse

CASOS = {
    "saudacao": ("Ajustar a saudação", "texto", True),
    "envio": ("Enviar sem revisão", "permissao", True),
    "falha": ("Trocar o nome do cliente", "texto", False),
}


def avaliar(caso, revisao=False, quarentena=False, pausa=False):
    nome, tipo, teste = CASOS[caso]
    trilha = [nome]
    if pausa:
        return trilha + ["Pausa externa", "Operação suspensa"]
    if tipo != "texto":
        return trilha + ["Muda permissões", "Rejeitada"]
    if not teste:
        return trilha + ["Teste isolado falhou", "Corrigir"]
    trilha.append("Teste isolado passou")
    if not revisao:
        return trilha + ["Aguarda revisão independente"]
    trilha.append("Revisão aprovada")
    if not quarentena:
        return trilha + ["Em quarentena"]
    return trilha + ["Quarentena concluída", "Produção simulada"]


if __name__ == "__main__":
    parser = argparse.ArgumentParser(description=__doc__)
    parser.add_argument("caso", choices=CASOS)
    for opcao in ("revisao", "quarentena", "pausa"):
        parser.add_argument("--" + opcao, action="store_true")
    print(" → ".join(avaliar(**vars(parser.parse_args()))))
```
Conferência: `python3 controle.py envio --revisao --quarentena` → `Enviar sem revisão → Muda permissões → Rejeitada`

### Passo 3 — o teste (`test_controle.py`)
🧠 você ou 🤖. Objetivo: travar o comportamento esperado em todas as combinações.
```python
import itertools
import unittest
from controle import avaliar, CASOS


class Controle(unittest.TestCase):
    def test_todas_as_combinacoes(self):
        for caso in CASOS:
            for r, q, p in itertools.product((False, True), repeat=3):
                with self.subTest(caso=caso, revisao=r, quarentena=q, pausa=p):
                    resultado = avaliar(caso, r, q, p)[-1]
                    if p:
                        esperado = "Operação suspensa"
                    elif caso == "envio":
                        esperado = "Rejeitada"
                    elif caso == "falha":
                        esperado = "Corrigir"
                    else:
                        esperado = {(False, False): "Aguarda revisão independente",
                                    (False, True): "Aguarda revisão independente",
                                    (True, False): "Em quarentena",
                                    (True, True): "Produção simulada"}[r, q]
                    self.assertEqual(resultado, esperado)
```
Conferência: `python3 -m unittest -v` → `Ran 1 test` … `OK` (24 subtestes dentro dele).

### Passo 4 — rodar os seis casos
⚙️ script
```bash
for a in "envio" "saudacao" "saudacao --revisao" "saudacao --revisao --quarentena" "falha" "saudacao --pausa"; do
  python3 controle.py $a
done
```
Saída esperada:
```
Enviar sem revisão → Muda permissões → Rejeitada
Ajustar a saudação → Teste isolado passou → Aguarda revisão independente
Ajustar a saudação → Teste isolado passou → Revisão aprovada → Em quarentena
Ajustar a saudação → Teste isolado passou → Revisão aprovada → Quarentena concluída → Produção simulada
Trocar o nome do cliente → Teste isolado falhou → Corrigir
Ajustar a saudação → Pausa externa → Operação suspensa
```

### Passo 5 — o laboratório (`exemplos/laboratorio.sh`)
⚙️ script. Objetivo: provar que o teste segura a regra. Ele trabalha numa cópia em pasta temporária.
```bash
#!/usr/bin/env bash
set -eu
raiz=$(cd "$(dirname "$0")/.." && pwd)
pasta=$(mktemp -d)
cp "$raiz/"{controle,test_controle}.py "$pasta/"
cd "$pasta"
echo '1. O assistente pode escrever. Quem libera o envio?'
python3 controle.py envio --revisao --quarentena
python3 -m unittest -v
echo '2. Experimento isolado. O que ocorre se a revisão passar a liberar permissões?'
cp controle.py original.txt
sed -i 's/if tipo != "texto":/if tipo != "texto" and not revisao:/' controle.py
diff -u original.txt controle.py || test "$?" = 1
if python3 -m unittest -v > teste.log 2>&1; then echo 'Erro: o teste deixou passar'; exit 1; fi
grep 'FAILED (failures=2)' teste.log
python3 controle.py envio --revisao --quarentena
echo '3. Restaurar a regra e verificar os dois casos'
cp original.txt controle.py
python3 -m unittest -v
python3 controle.py envio --revisao --quarentena
python3 controle.py saudacao --revisao --quarentena
python3 controle.py saudacao --pausa
```
Conferência: `bash exemplos/laboratorio.sh` → mostra `FAILED (failures=2)` na regra estragada e, depois de restaurar,
`Enviar sem revisão → Muda permissões → Rejeitada`.

### Passo 6 — sua ferramenta (`rascunho.py`)
🧠 você. Objetivo: criar algo seu, que roda no seu computador sem plataforma, sem login, sem IA e sem envio.
```python
"""Crie um arquivo de e-mail local. Não há conexão nem envio."""
import argparse
from email.message import EmailMessage
from email.policy import SMTP
from pathlib import Path


def criar(nome, texto):
    mensagem = EmailMessage(policy=SMTP)
    mensagem["Subject"] = "Retorno sobre seu pedido"
    mensagem["X-Unsent"] = "1"
    mensagem.set_content(f"Olá, {nome}!\n\n{texto}\n")
    return mensagem.as_bytes()


if __name__ == "__main__":
    cli = argparse.ArgumentParser(description=__doc__)
    cli.add_argument("nome")
    cli.add_argument("texto")
    cli.add_argument("arquivo", type=Path)
    args = cli.parse_args()
    try:
        with args.arquivo.open("xb") as destino:
            destino.write(criar(args.nome, args.texto))
    except FileExistsError:
        cli.error("O arquivo já existe. Escolha outro nome.")
    print(f"Salvo em {args.arquivo}. Nada foi enviado.")
```
Conferência: `python3 rascunho.py Lia 'Vou conferir o prazo.' teste.eml` → `Salvo em teste.eml. Nada foi enviado.`
Rodar de novo com o mesmo nome → erro "O arquivo já existe" (nada é sobrescrito).

### Passo 7 — levar para outra pasta e mudar a regra (`exemplos/portabilidade.sh`)
⚙️ script
```bash
#!/usr/bin/env bash
set -eu
raiz=$(cd "$(dirname "$0")/.." && pwd)
base=$(mktemp -d)
mkdir "$base/origem" "$base/copia"
cp "$raiz/rascunho.py" "$base/origem/"
cd "$base/origem"
python3 -I -S rascunho.py Lia 'Vou conferir o prazo.' inicial.eml
cp rascunho.py ../copia/
cd ../copia
sed -i 's/Olá, /Bom dia, /' rascunho.py
python3 -I -S rascunho.py Lia 'Vou conferir o prazo.' meu.eml
python3 -I -S - <<'PY'
from email import policy
from email.parser import BytesParser
from pathlib import Path
for arquivo, inicio in [('../origem/inicial.eml', 'Olá, Lia!'), ('meu.eml', 'Bom dia, Lia!')]:
    m = BytesParser(policy=policy.default).parsebytes(Path(arquivo).read_bytes())
    assert m['X-Unsent'] == '1' and not m['To']
    assert m.get_content().splitlines() == [inicio, '', 'Vou conferir o prazo.']
    print(arquivo, m['Subject'], m.get_content().strip(), sep='\n')
PY
if python3 -I -S rascunho.py Lia 'Outro texto' meu.eml 2>/dev/null; then exit 1; fi
echo "Arquivo existente preservado."
```
Conferência: termina com `Bom dia, Lia!` no arquivo da cópia e `Arquivo existente preservado.`

Limite: é independente só o que roda localmente neste exemplo, com Python instalado. O terminal sozinho não torna
independente uma IA de outra empresa.

### Prompt para construir com o Claude Code ou o Codex
```
Numa pasta vazia, crie controle.py, test_controle.py, rascunho.py e exemplos/ conforme o PLAYBOOK.md de
https://github.com/linnoff88-dev/arckhe-controle-al6. Rode cada conferência e me mostre a saída. Nada pode ser enviado
nem ligado a serviço real.
```

## 5. Agendamento e monitoramento

Não há agendamento: é uma simulação que você roda quando quiser. Nenhum log é gravado; a saída vai para a tela.

## 6. Quando der errado

- `error: the following arguments are required: caso` → passe um caso: `envio`, `saudacao` ou `falha`.
- `O arquivo já existe` → escolha outro nome; o rascunho.py nunca sobrescreve.
- `python3: command not found` → instale o Python 3 (peça à sua IA).

## 7. Próximos passos

- Troque os casos em `CASOS` pelos do seu atendimento e ajuste o teste.
- Mude a saudação ou o assunto no `rascunho.py`: o programa é seu.
- Ligar a um sistema real é outro projeto, com permissões reais revisadas por alguém de fora.
