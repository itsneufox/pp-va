# pp-va

[English](README.md) | Português (Brasil)

[![open.mp](https://img.shields.io/badge/open.mp-✔-green.svg)](https://www.open.mp/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Repasse de argumentos variádicos em Pawn usando PawnPlus. Traz funções de formatação
reutilizáveis baseadas no PawnPlus, além de espalhamento direto de argumentos (opcional).

## Funcionalidades

- `PP_Format`, `PP_Printf` e `PP_FormatReturn` para formatar os argumentos opcionais de uma função wrapper
- `PP_GetArgumentReferences` para passar os argumentos brutos para outras natives como uma lista do PawnPlus
- Espalhamento direto de argumentos com `___(n)`, que pode ser desligado com `PP_VA_DISABLE_SPREAD`

## Requisitos

- open.mp e suas includes padrão.
- [PawnPlus](https://github.com/IS4Code/PawnPlus): instale um par include/plugin
  da mesma versão e carregue o plugin. Testado com a 1.5.3.
- O compilador testado é o Pawn 3.10.11.

## Instalação

Copie o conteúdo de `includes/` para a pasta de includes do seu compilador, incluindo
a pasta `amx_assembly/` que vem junto, e use
`#include <pp-va>`. Isto é uma biblioteca de include, não um plugin de servidor separado.

## Uso

### Formatando os argumentos de um wrapper

```pawn
#include <pp-va>

stock SendFormatted(playerid, colour, const template[], OPEN_MP_TAGS:...)
{
    new output[144];
    PP_Format(output, sizeof(output), template, 3);
    return SendClientMessage(playerid, colour, "%s", output);
}

// The first three parameters are fixed; the remaining ones are forwarded.
// SendFormatted(playerid, -1, "%s earned $%d", "Alice", 500);
```

### Imprimindo e retornando arrays formatados

```pawn
stock SendFormatted(playerid, colour, const template[], AnyTag:...)
{
    new output[144];
    PP_Format(output, sizeof(output), template, 3);
    return SendClientMessage(playerid, colour, "%s", output);
}

stock MakeMessage(const template[], AnyTag:...)
{
    return PP_FormatReturn(template, 1);
}

stock LogMessage(const template[], AnyTag:...)
{
    return PP_Printf(template, 1);
}
```

`PP_Printf(template, first, levels = 1)` e
`PP_FormatReturn(template, first, levels = 1)` usam a mesma convenção de profundidade
do chamador que o `PP_Format`. O `PP_FormatReturn` retorna um array com `PP_VA_RETURN_SIZE` células
(padrão 144, contando o terminador). Defina essa constante antes de incluir o
pp-va para escolher outro tamanho. Os três wrappers mantêm o template literal
quando não há argumentos opcionais.

Para chamar outras natives sem o espalhamento direto, use `PP_GetArgumentReferences()`
com a expansão de argumentos de lista do PawnPlus.

### Espalhamento direto de argumentos

O espalhamento direto de argumentos vem ativado por padrão:

```pawn
#include <pp-va>

stock LogMessage(const template[], AnyTag:...)
{
    return printf(template, ___(1));
}
```

`___(n)` repassa os argumentos do chamador a partir do índice `n`. Neste exemplo,
o `1` pula o `template`. `___` sem parênteses começa do índice zero. A quantidade
pulada tem que ser uma constante em tempo de compilação. As células repassadas precisam ser referências,
como acontece em `AnyTag:...`, arrays e parâmetros `&`; pule valores escalares fixos.

Dá para colocar argumentos antes e depois de um espalhamento:

```pawn
stock PrintBetween(AnyTag:...)
{
    printf("%d %s %d %d", 5, ___(0), 8);
}
// PrintBetween("hello", 42); prints: 5 hello 42 8
```

A função de destino precisa aceitar a expressão numa posição de parâmetro variádico. Isso
não burla a checagem de tipos do Pawn nem preenche declarações arbitrárias de parâmetros fixos.
Use um espalhamento por chamada. Chamadas aninhadas com seus próprios espalhamentos,
repasse recursivo e funções que retornam arrays são suportados.

Os headers necessários do [pawn-lang/amx_assembly](https://github.com/pawn-lang/amx_assembly)
vêm junto em `includes/amx_assembly/`, com os avisos originais de copyright e licença.
Não precisa instalar nada à parte. Se você definir `PP_VA_DISABLE_SPREAD`,
só o `pp-va.inc` deste pacote é necessário. O espalhamento varre e reescreve os pontos de chamada
quando o PawnPlus inicializa o script, o que deixa a inicialização um pouco mais pesada.

Testado com o interpretador Pawn 3.10.11 de 32 bits no Linux/open.mp e com os níveis
de otimização do compilador `-O0` e `-O1`. `-O2`, execução JIT e suspender uma task do PawnPlus
durante uma chamada com espalhamento não são suportados. Chamadas de marcador não suportadas abortam a
invocação atual em vez de repassar um inteiro comum por engano.

`PP_VA_MAX_NESTED_SPREADS` tem padrão de 4 expressões de espalhamento aninhadas;
`PP_VA_MAX_SPREAD_FRAMES` tem padrão de 128 frames de espalhamento ativos. Defina antes
de incluir o pp-va se precisar. O scanner AMX standalone exige
`CODE_SCAN_MAX_PATTERN >= 64`; o pp-va define como 64 quando ainda não estiver definido.
Reserve pelo menos 8192 células de stack/heap para a inicialização com os limites padrão.

### Desativando o espalhamento

Para desativar o espalhamento, defina `PP_VA_DISABLE_SPREAD` antes de incluir o pp-va:

```pawn
#define PP_VA_DISABLE_SPREAD
#include <pp-va>
```

As funções `PP_*` continuam funcionando sem a dependência do AMX. Ao migrar para um compilador
com suporte próprio a espalhamento, use essa opção e adapte as chamadas à sintaxe do
compilador conforme necessário. O pp-va não assume nada sobre a sintaxe de compiladores futuros.

### API

#### PP_Format(output[], size, const template[], first, levels = 1)

Formata os argumentos opcionais do chamador alvo com a native `format` do open.mp.
`first` é o número de parâmetros fixos desse chamador, não desta função.
`levels = 1` seleciona o chamador direto; use 2 para repassar a partir do chamador dele.
O valor de retorno é o resultado do `format`.

Strings, inteiros, floats, largura, precisão e escape seguem as regras de formatação
do open.mp. A saída é limitada por `size`, contando o terminador. Quando não há
argumentos opcionais, o template é copiado literalmente: `%d` e `%%` ficam intactos.

#### List:PP_GetArgumentReferences(first, levels = 1)

Retorna uma lista do PawnPlus com as células brutas dos argumentos depois dos parâmetros fixos.
Os parâmetros variádicos do Pawn são referências, então essas células guardam endereços, não cópias
de strings ou valores escalares. Assim a native de destino pode interpretar os próprios formatos.

```pawn
stock String:DynamicFormat(const template[], AnyTag:...)
{
    new List:arguments = PP_GetArgumentReferences(1);
    new result;
    new amx_err:error = pawn_try_call_native("str_format", result, "sl", template, arguments);
    list_delete(arguments);
    if (error != amx_err_none) return str_new(template);
    return String:result;
}
```

Quem chama é dono da lista retornada, mesmo quando ela vem vazia. Chame `list_delete`
quando terminar. Apagar a lista não apaga os argumentos originais.
Use a lista de forma síncrona, enquanto o chamador selecionado e o armazenamento dos argumentos
ainda existem. Nunca guarde a lista para um timer, nem mantenha depois que esse chamador retornar, nem suspenda uma
task do PawnPlus enquanto estiver usando. Não trate essas células como valores próprios.
`first` não pode ser negativo e `levels` precisa apontar para um frame de chamador que exista.

A pequena string temporária de assinatura é limpa automaticamente pelo PawnPlus.
As listas criadas pelo `PP_Format` são liberadas internamente no caminho normal de retorno.

Para repassar mais fundo, a profundidade é relativa à função que está sendo chamada:

```pawn
stock FormatOuter(output[], size, const template[], first)
{
    return PP_Format(output, size, template, first, 2);
}

stock Outer(const template[], OPEN_MP_TAGS:...)
{
    new output[144];
    FormatOuter(output, sizeof(output), template, 1);
    print(output);
}
```

## Testes

Use `--include-dir /path/to/includes` quando as dependências estiverem instaladas fora
da pasta de includes padrão do compilador. Essa opção pode ser repetida.

```bash
python3 tests/run.py --server-root /path/to/openmp-server
```

A pasta do servidor Linux precisa ter o `omp-server`, o `qawno/pawncc`, os componentes
padrão direto em `components/`, e o PawnPlus e o CrashDetect em `plugins/`.
Para uma estrutura de componentes diferente, passe `--components-dir /path/to/components`.
O runner compila um fixture e sobe um servidor temporário numa porta efêmera
em localhost. Ele nunca roda o seu gamemode de verdade nem conecta em banco de dados.
Os testes cobrem saída do printf, repasse de escalares/strings, chamadores aninhados, funções que retornam arrays,
templates sem argumentos, strings vazias, saída limitada e formatos dinâmicos do PawnPlus.

Para testar o espalhamento com os headers AMX inclusos, adicione `--spread`. Rode com
`--optimization 0` e `--optimization 1` para checar os dois modos suportados. A suíte
normal verifica que `___` não fica definido quando `PP_VA_DISABLE_SPREAD` está definido.

## Releases

Dê push numa tag de versão em um commit que tenha o workflow de release para publicar uma release no GitHub:

```bash
git tag -a v1.0.0 -m "Release v1.0.0"
git push origin v1.0.0
```

Use `vMAJOR.MINOR.PATCH` para versões estáveis, ou adicione `-alpha.N`, `-beta.N`
ou `-rc.N` para pré-releases (por exemplo, `v1.1.0-beta.1`).
O workflow publica arquivos ZIP e tar.gz com a include, o exemplo,
a documentação, a licença e a lista de dependências, além do `SHA256SUMS` e de notas
de release geradas automaticamente. Os headers `amx_assembly` necessários vão junto;
o open.mp e o PawnPlus precisam ser instalados à parte.

## Aviso sobre IA

Ferramentas de IA ajudaram em partes do código e da documentação. Revise o código-fonte e teste a biblioteca no seu próprio servidor antes de usar em produção.

## Licença

Este projeto está licenciado sob a Licença MIT. Veja [LICENSE](LICENSE).
O `pp-va.inc` contém código adaptado do y_va do YSI, de Alex "Y_Less" Cole e colaboradores, distribuído sob a Mozilla Public License 1.1 (incluída em [LICENSE](LICENSE)); a atribuição está preservada no cabeçalho do código. Os headers `amx_assembly` inclusos mantêm os avisos de licença originais.
