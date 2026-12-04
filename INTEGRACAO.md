# Integração: sistema de gestão → Precifica

O sistema de gestão da i Jorn **alimenta** o Precifica. Hoje isso é feito por arquivo:
o sistema gera um `.json` e o dentista clica em **📥 Importar do sistema de gestão**
(em *Meus Procedimentos* ou no *Painel de resultados*). No futuro, o mesmo formato
pode ser gravado direto no banco (ver "Próximo passo").

## Formato do arquivo (JSON, versão 1)

```json
{
  "versao": 1,
  "origem": "Sistema de gestão i Jorn",
  "geradoEm": "2026-12-01",
  "procedimentos": [
    {"nome": "Restauração em resina", "quantidadeMes": 40, "duracaoMin": 60, "precoAtual": 250},
    {"nome": "Tratamento de canal (completo)", "quantidadeMes": 6, "duracaoMin": 90, "sessoes": 2, "precoAtual": 900},
    {"nome": "Coroa / prótese fixa (por dente)", "quantidadeMes": 4, "duracaoMin": 60, "sessoes": 3, "precoAtual": 1500, "custoLaboratorio": 450},
    {"nome": "Manutenção ortodôntica (mensalidade)", "tipo": "mensal", "quantidadeMes": 50, "duracaoMin": 30, "precoAtual": 180}
  ],
  "custosFixos": [
    {"item": "Aluguel de sala / consultório / clínica", "valorMensal": 3500},
    {"item": "Contador", "valorMensal": 600}
  ],
  "materialMensal": 2500,
  "agenda": {"diasPorSemana": 5, "horasPorDia": 8, "ocupacao": 0.75},
  "realizado": {"periodo": "2026-11", "faturamento": 42000, "atendimentos": 180, "despesas": 21000}
}
```

Todos os campos são opcionais — o Precifica usa o que vier.

| Campo | O que é | Observações |
|---|---|---|
| `procedimentos[].nome` | Nome do procedimento | Se já existir um com o mesmo nome (sem diferenciar maiúsculas/acentos), é atualizado; senão é criado. Os procedimentos de exemplo são removidos. |
| `quantidadeMes` | Quantos foram feitos/agendados no mês | Em tratamento com várias sessões: quantos tratamentos **começam** no mês. Em mensalidade: pacientes ativos. |
| `duracaoMin` | Minutos de cadeira | Por sessão. |
| `sessoes` | Nº de sessões do tratamento | > 1 vira "Várias sessões" e o preço é do tratamento inteiro. |
| `tipo` | `"mensal"` para mensalidade (ortodontia) | |
| `precoAtual` | Quanto a clínica cobra hoje (R$) | Base do plano de ação e do "dinheiro deixado na mesa". |
| `custoLaboratorio` | Laboratório/prótese por atendimento (R$) | |
| `custosFixos[].item` | Nome do custo | Precisa ser igual a um item de *Meu Negócio* (lista abaixo). Os que não baterem aparecem numa mensagem para a pessoa lançar à mão. |
| `custosFixos[].valorMensal` | Valor por mês (R$) | |
| `materialMensal` | Gasto médio de material clínico por mês (R$) | |
| `agenda.ocupacao` | Ocupação da agenda | 0–1 (ex.: 0.75) ou 0–100. |
| `realizado` | Números reais de um mês | Alimenta o gráfico "Real x planejado" do Painel. Guarda os últimos 12 meses. `periodo` no formato `AAAA-MM`. |

### Itens aceitos em `custosFixos[].item`

Espaço: Aluguel de sala / consultório / clínica · Condomínio comercial · IPTU comercial · Luz / energia da sala · Água · Internet e telefone · Limpeza (diarista, produtos) · Manutenção predial e reformas · Segurança (alarme, câmeras) · Decoração e ambientação

Equipamentos: Depreciação de equipamentos · Licenças de software clínico/prontuário eletrônico · Computador, impressora, câmera · Manutenção de cadeira, compressor e bomba a vácuo · Dosimetria e laudos do raio-X

Equipe: Secretária / recepcionista (salário + encargos) · Auxiliar técnico (enfermeiro, aux. odonto, estagiário) · Contador · Treinamentos e atualizações da equipe

Materiais: Material de escritório (papel, canetas, impressos) · Água, café, lanche para pacientes · Descartáveis gerais (papel toalha, álcool) · EPIs da equipe

Biossegurança: Testes biológicos e químicos da autoclave · Coleta de resíduos de saúde (lixo infectante) · Lavanderia (jalecos, campos, toalhas)

Marketing: Tráfego pago (Meta, Google) · Site e hospedagem · Cartões, panfletos, material gráfico · Assinaturas (Canva, apps, IA)

Administrativo: Anuidades de conselho (CRM, CRO, CRP, CAU, CRC) · Seguros de responsabilidade profissional · Alvarás e licenças (Vigilância Sanitária) · Tarifas bancárias e taxas de pagamento

Reserva: Caixa mínimo da operação · Imprevistos (10%)

## Também aceita CSV (só procedimentos)

```
nome;quantidade_mes;duracao_min;preco_atual;sessoes;laboratorio
Restauração em resina;40;60;250;1;0
Coroa / prótese fixa (por dente);4;60;1500;3;450
```

Separador `;` ou `,`. Os nomes das colunas podem variar um pouco (ex.: "procedimento", "qtd", "tempo", "valor").

## Próximo passo (integração automática)

O Precifica guarda os dados no Firestore em `users/{uid}/modelos/prestador`. Para o
sistema alimentar sem o dentista clicar em nada, o caminho mais seguro é o sistema
gravar o JSON acima em `users/{uid}/importacoes/{id}` (com regra de segurança só para
o servidor do sistema) e o Precifica aplicar a importação ao abrir. Isso precisa
combinar como o sistema identifica o mesmo dentista (e-mail é o mais simples).
