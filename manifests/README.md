Os YAMLs descrevem a demo. Antes de aplicar em outro cluster:

- troque os placeholders `<AISTOR_ACCESS_KEY>` e `<AISTOR_SECRET_KEY>`
- confirme a storage class `gp3-csi` e o domínio de rotas
- não reaplique o gateway de inferência por cima do objeto vivo sem conferir os outros namespaces já permitidos

O ConfigMap `fraude-serve` é criado a partir de `08-model-serving/serve.py`:

```bash
oc create configmap fraude-serve -n repositorio --from-file=serve.py=manifests/08-model-serving/serve.py
```

O Model Registry fica em `10-model-registry/`. Aplique o `ModelRegistry` antes do RoleBinding: a Role `registry-user-repositorio` só existe depois que o operator reconcilia o CR. O modelo `fraude-classifier` e a versão `1` estão no banco do registry, não nestes YAMLs.

O TrustyAI do projeto está em `12-trustyai/`. O `TrustyAIService` tem de se chamar `trustyai-service`. As 202 inferências e os pedidos `spd-produto` e `dir-produto` ficam no PVC, não neste YAML.

A observabilidade do dashboard de LLMs está em `11-observability/`. O `cluster-monitoring-config` liga o user-workload monitoring; aplique esse ConfigMap antes do ServiceMonitor do Llama. O `spec.monitoring` do `DSCInitialization` `default-dsci` foi ajustado no cluster (Prometheus 10Gi / 15d, Tempo 10Gi / 24h, uma réplica do collector) e não está num YAML parcial, para um `oc apply` incompleto não apagar o resto do DSCI.

O ConfigMap `fraude-spark-job` junta o script e as 8 transações originais:

```bash
oc create configmap fraude-spark-job -n repositorio \
  --from-file=fraude_resumo.py=manifests/03-spark/fraude_resumo.py \
  --from-file=transacoes.csv=manifests/03-spark/transacoes-originais.csv
```
