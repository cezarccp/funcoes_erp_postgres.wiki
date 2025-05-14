# 📄 Função: funcao_ed_codigo_contabil

**Objetivo:** Montar o código contábil estruturado (`plc_codcta_ed`) a partir dos níveis N1, N2 e N3; definir tipo de conta (S/A), grau e tipo de movimento.

## 🎯 Regras de Negócio

- Se `plc_codcta_n1` < 1 não formata código.
- Nível 1: define código `'N1'`, tipo sintética e grau 1.
- Nível 2: concatena `'.NN'`, tipo sintética e grau 2.
- Nível 3: concatena `'.NNN'`, tipo analítica e grau 3.
- Tipo de movimento: `'+'` para N1=1, `'-'` para N1=2.
- Emite `RAISE NOTICE` após montagem.

## 🧠 Detalhamento do Funcionamento

1. Verifica `NEW.plc_codcta_n1 >= 1` e monta código nível 1.
2. Verifica `NEW.plc_codcta_n2 >= 1` e adiciona nível 2.
3. Verifica `NEW.plc_codcta_n3 >= 1` e adiciona nível 3.
4. Define `plc_tipo_movimento` baseado em `plc_codcta_n1`.
5. Emite `RAISE NOTICE`.

## ⚙️ Código

```sql
CREATE OR REPLACE FUNCTION public.funcao_ed_codigo_contabil()
RETURNS trigger AS $$
BEGIN
  -- 29/04/2025 - Cezar
  -- Monta o código contábil estruturado (plc_codcta_ed) e define tipo/grau/movimento.

  IF NEW.plc_codcta_n1 >= 1 THEN
    NEW.plc_codcta_ed := NEW.plc_codcta_n1::text;
    NEW.plc_tipo_conta := 'S';
    NEW.plc_grau_conta := 1;
  END IF;

  IF NEW.plc_codcta_n2 >= 1 THEN
    NEW.plc_codcta_ed :=
      NEW.plc_codcta_n1::text || '.' || to_char(NEW.plc_codcta_n2, 'FM09');
    NEW.plc_tipo_conta := 'S';
    NEW.plc_grau_conta := 2;
  END IF;

  IF NEW.plc_codcta_n3 >= 1 THEN
    NEW.plc_codcta_ed :=
      NEW.plc_codcta_n1::text || '.' ||
      to_char(NEW.plc_codcta_n2, 'FM09') || '.' ||
      to_char(NEW.plc_codcta_n3, 'FM009');
    NEW.plc_tipo_conta := 'A';
    NEW.plc_grau_conta := 3;
  END IF;

  IF NEW.plc_codcta_n1 = 1 THEN
    NEW.plc_tipo_movimento := '+';
  ELSIF NEW.plc_codcta_n1 = 2 THEN
    NEW.plc_tipo_movimento := '-';
  END IF;

  RAISE NOTICE 'Executou montagem: % / Tipo: % / Grau: %',
    NEW.plc_codcta_ed, NEW.plc_tipo_conta, NEW.plc_grau_conta;

  RETURN NEW;
END;
$$ LANGUAGE plpgsql VOLATILE COST 100;
```

## 🧩 Trigger Associada

```sql
CREATE TRIGGER ed_codigo_contabil
BEFORE INSERT OR UPDATE ON public.plano_conta
FOR EACH ROW
EXECUTE FUNCTION public.funcao_ed_codigo_contabil();
```

## 🧪 Roteiro de Testes

| Condição                                     | Ação Esperada                                                                                          |
|----------------------------------------------|--------------------------------------------------------------------------------------------------------|
| Inserir N1=1, N2/N3 nulos                    | plc_codcta_ed='1', plc_tipo_conta='S', plc_grau_conta=1, plc_tipo_movimento='+'                        |
| Inserir N1=2, N2=3, N3 nulo                 | plc_codcta_ed='2.03', plc_tipo_conta='S', plc_grau_conta=2, plc_tipo_movimento='-'                     |
| Inserir N1=5, N2=10, N3=15                  | plc_codcta_ed='5.10.015', plc_tipo_conta='A', plc_grau_conta=3                                          |
| Atualizar N1/N2/N3 e verificar atribuições   | Código e atributos atualizados corretamente                                                            |

## 🧪 Testes Unitários com RAISE NOTICE

```plpgsql
DO $$
BEGIN
  BEGIN
    INSERT INTO public.plano_conta (plc_codcta_n1) VALUES (1);
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste 1: %', SQLERRM;
  END;

  BEGIN
    INSERT INTO public.plano_conta (plc_codcta_n1, plc_codcta_n2) VALUES (2,3);
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste 2: %', SQLERRM;
  END;

  BEGIN
    INSERT INTO public.plano_conta (plc_codcta_n1, plc_codcta_n2, plc_codcta_n3) VALUES (5,10,15);
  EXCEPTION WHEN OTHERS THEN
    RAISE NOTICE 'Teste 3: %', SQLERRM;
  END;
END;
$$;
```

## 🔁 Código de Rollback da Trigger

```sql
DROP TRIGGER IF EXISTS ed_codigo_contabil ON public.plano_conta;
```

## 🗂 Metadados

- **Função:** funcao_ed_codigo_contabil
- **Versão:** 1.0
- **Status:** ![badge](https://img.shields.io/badge/status-cr%C3%ADtica-red)
- **Última revisão:** 14/05/2025 20:00

## 🔎 Index

Esta função será adicionada no `index_com_busca.html` sob o grupo: **Funções**, em ordem alfabética.
