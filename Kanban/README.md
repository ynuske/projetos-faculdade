# 🗂️ Quadro Kanban em Python (Tkinter)

Gerenciador de tarefas no estilo **Kanban**, com interface gráfica feita em **Python + Tkinter** e persistência em **JSON**. O projeto foi desenvolvido para praticar **Programação Orientada a Objetos** (herança, sobrescrita, polimorfismo e composição) em uma aplicação desktop completa.

![Python](https://img.shields.io/badge/Python-3.8%2B-blue?logo=python&logoColor=white)
![Tkinter](https://img.shields.io/badge/GUI-Tkinter-informational)
![Dependências](https://img.shields.io/badge/depend%C3%AAncias-nenhuma-brightgreen)

<!-- Adicione aqui uma captura de tela do programa, por exemplo:
![Quadro Kanban](docs/screenshot.png)
-->

## ✨ Funcionalidades

- **Três colunas:** A Fazer, Fazendo e Concluído, com contador de tarefas em cada uma.
- **Cadastro de tarefas** com título, descrição, prioridade (Baixa, Média, Alta) e prazo opcional.
- **Edição completa** de qualquer tarefa (título, descrição, prioridade, prazo e coluna), pelo botão **Editar** ou com **duplo clique** no cartão.
- **Mover tarefas** entre colunas com os botões de cada cartão.
- **Exclusão com confirmação**, para evitar apagar sem querer.
- **Validação de dados:** título obrigatório e prazo no formato `dd/mm/aaaa` (datas inexistentes, como 31/02, são recusadas).
- **Salvamento automático** em arquivo JSON a cada alteração: as tarefas continuam ali quando o programa é aberto de novo.
- **Layout responsivo:** as três colunas têm sempre a mesma largura e acompanham o tamanho da janela; o texto dos cartões quebra de linha automaticamente.
- **Rolagem independente** em cada coluna, inclusive com a roda do mouse.
- **Tema escuro** (paleta inspirada no Catppuccin Mocha).

## 🚀 Como executar

### Requisitos

- **Python 3.8 ou superior**
- **Tkinter** (já vem instalado no Python para Windows e macOS)

Nenhuma biblioteca externa é necessária: o projeto usa apenas a biblioteca padrão (`tkinter`, `json`, `os` e `datetime`).

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
cd NOME-DO-REPOSITORIO

# 2. Execute o programa
python ui_kanban.py
```

> Em alguns sistemas, o comando é `python3 ui_kanban.py`.

### Instalando o Tkinter no Linux

Em algumas distribuições o Tkinter é um pacote separado:

```bash
# Debian / Ubuntu
sudo apt install python3-tk

# Fedora
sudo dnf install python3-tkinter

# Arch Linux
sudo pacman -S tk
```

> **Dica:** os emojis das prioridades (🟢🟡🔴) e do prazo (⏰) precisam de uma fonte de emoji no sistema. No Linux, instalar o pacote `noto-fonts-emoji` (ou equivalente) resolve caso apareçam como círculos cinzas.

## 🖱️ Como usar

| Ação | Como fazer |
|---|---|
| **Adicionar tarefa** | Preencha o formulário no topo e clique em **+ Adicionar Tarefa** (ou pressione `Enter`). A tarefa entra na coluna **A Fazer**. |
| **Mover tarefa** | Use os botões **← Coluna anterior** e **Próxima coluna →** do cartão. |
| **Editar tarefa** | Clique em **Editar** ou dê um duplo clique no cartão. Salve com **Salvar** ou `Enter`; cancele com `Esc`. |
| **Excluir tarefa** | Clique em **✕** e confirme. |
| **Rolar uma coluna** | Use a roda do mouse sobre a coluna ou a barra de rolagem. |

O campo **Prazo** é opcional. Se for preenchido, deve estar no formato `dd/mm/aaaa`.

## 📁 Estrutura do projeto

```
.
├── ui_kanban.py          # Código-fonte completo da aplicação
├── quadro_kanban.json    # Criado automaticamente ao salvar a primeira tarefa
└── README.md
```

## 🧱 Arquitetura

O código é dividido em camadas, com o **modelo** (dados) separado da **interface** (tela):

| Camada | Classes / funções | Responsabilidade |
|---|---|---|
| **Utilitários** | `validar_data`, `criar_entrada`, `criar_botao` | Validação de data e criação de widgets com o estilo padrão |
| **Modelo** | `Tarefa`, `TarefaComPrazo`, `ProjetoKanban`, `criar_tarefa` | Dados das tarefas, regras e persistência em JSON (sem nada de Tkinter) |
| **Interface** | `ColunaKanban`, `DialogoEditarTarefa`, `AppKanban` | Desenho das colunas e cartões, janela de edição e controle das ações do usuário |

### Diagrama de classes

```mermaid
classDiagram
    class Tarefa {
        +NIVEIS_PRIORIDADE
        +titulo
        +descricao
        +prioridade
        +status
        +para_dicionario()
        +de_dicionario(dados)$
    }
    class TarefaComPrazo {
        +data_limite
        +para_dicionario()
        +de_dicionario(dados)$
    }
    class ProjetoKanban {
        +nome
        +tarefas
        +adicionar_tarefa(tarefa)
        +remover_tarefa(tarefa)
        +substituir_tarefa(antiga, nova)
        +salvar_para_json(arquivo)
        +carregar_de_json(arquivo)
    }
    class ColunaKanban {
        +chave_status
        +adicionar_cartao(tarefa)
        +limpar()
        +atualizar_contador(quantidade)
        +rolar(direcao)
        +restaurar_rolagem(posicao)
    }
    class DialogoEditarTarefa {
        +resultado
    }
    class AppKanban {
        +projeto
        +widgets_colunas
        +tratar_adicionar_tarefa()
        +editar_tarefa(tarefa)
        +mover_tarefa(tarefa, novo_status)
        +excluir_tarefa(tarefa)
        +atualizar_quadro()
    }

    Tarefa <|-- TarefaComPrazo
    ProjetoKanban "1" o-- "*" Tarefa
    AppKanban "1" *-- "1" ProjetoKanban
    AppKanban "1" *-- "3" ColunaKanban
    AppKanban ..> DialogoEditarTarefa : abre
    tk_Frame <|-- ColunaKanban
    tk_Toplevel <|-- DialogoEditarTarefa
    tk_Tk <|-- AppKanban
```

### Fluxo de dados

1. Ao abrir, `AppKanban` cria o `ProjetoKanban` e carrega o arquivo JSON, recriando os objetos `Tarefa` e `TarefaComPrazo`.
2. `atualizar_quadro()` distribui as tarefas pelas colunas conforme o `status`, e cada coluna desenha os seus cartões.
3. O usuário clica em um botão do cartão, que chama um método da `AppKanban`.
4. A `AppKanban` altera os dados, chama `salvar_para_json()` e redesenha o quadro.

A tela é sempre desenhada **a partir dos dados**, nunca o contrário.

## 🎓 Conceitos de POO aplicados

| Conceito | Onde aparece |
|---|---|
| **Herança** | `TarefaComPrazo(Tarefa)`, `ColunaKanban(tk.Frame)`, `DialogoEditarTarefa(tk.Toplevel)`, `AppKanban(tk.Tk)` |
| **Sobrescrita** | `__init__`, `para_dicionario` e `de_dicionario` em `TarefaComPrazo` |
| **`super()`** | Reaproveita o construtor e o `para_dicionario` da classe pai |
| **Polimorfismo** | `salvar_para_json` chama `para_dicionario()` sem saber o tipo exato de cada tarefa |
| **Composição** | O projeto *tem* tarefas; a aplicação *tem* um projeto e três colunas |
| **Métodos de classe** | `de_dicionario` com `@classmethod` |
| **Atributo de classe** | `NIVEIS_PRIORIDADE` |
| **Fábricas** | `criar_tarefa`, `criar_entrada` e `criar_botao` |

## 💾 Formato dos dados

As tarefas são salvas em `quadro_kanban.json`. O campo `tipo` indica qual classe deve ser recriada ao carregar:

```json
{
  "nome_projeto": "Desenvolvimento de Software",
  "tarefas": [
    {
      "tipo": "padrao",
      "titulo": "Estudar herança em Python",
      "descricao": "Revisar super() e sobrescrita",
      "prioridade": "Média",
      "status": "Fazendo"
    },
    {
      "tipo": "com_prazo",
      "titulo": "Entregar relatório",
      "descricao": "Versão final em PDF",
      "prioridade": "Alta",
      "status": "A Fazer",
      "data_limite": "20/12/2026"
    }
  ]
}
```

> O arquivo é criado na pasta em que o programa é executado. Para começar do zero, basta apagá-lo.

## ⚠️ Limitações conhecidas

- Se o arquivo JSON estiver corrompido, o programa abre com o quadro vazio e o próximo salvamento sobrescreve o arquivo antigo.
- O prazo é guardado como texto (`dd/mm/aaaa`): é validado, mas ainda não é usado para ordenar tarefas ou destacar atrasos.
- O status é uma string; um valor inválido no JSON faz a tarefa não aparecer em nenhuma coluna.
- Não há opção de desfazer: a exclusão é definitiva (há apenas a confirmação).

## 🛣️ Ideias para o futuro

- [ ] Backup automático do JSON antes de sobrescrever
- [ ] Guardar o prazo como `date` e destacar tarefas atrasadas
- [ ] Ordenar os cartões pelo peso da prioridade (o campo `peso` já existe)
- [ ] Usar `Enum` para os status
- [ ] Arrastar e soltar cartões entre colunas
- [ ] Busca e filtro por prioridade
- [ ] Testes automatizados para as classes do modelo (`unittest` ou `pytest`)

## 🤝 Contribuindo

Sugestões e melhorias são bem-vindas! Para contribuir:

1. Faça um *fork* do projeto
2. Crie uma branch: `git checkout -b minha-melhoria`
3. Faça o *commit*: `git commit -m "Adiciona minha melhoria"`
4. Envie para o repositório: `git push origin minha-melhoria`
5. Abra um *Pull Request*

## 📄 Licença

Defina aqui a licença do projeto (por exemplo, [MIT](https://choosealicense.com/licenses/mit/)).

## 👤 Autor

Desenvolvido por **SEU NOME** · [GitHub](https://github.com/SEU-USUARIO)
