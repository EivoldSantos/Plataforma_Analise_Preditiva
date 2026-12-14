# Plataforma de Análise Preditiva com IoT simulado

Plataforma de monitoramento que simula um dispositivo IoT gerando medições de **corrente elétrica, temperatura e umidade**, grava os dados no **DuckDB**, mostra tudo num dashboard em **Streamlit** e usa o **Prophet** para prever os próximos valores e apontar a necessidade de manutenção preventiva.

> 🇺🇸 **English:** Predictive maintenance demo: a simulated IoT device (Azure IoT Hub SDK) generates current, temperature and humidity readings stored in DuckDB, shown in a Streamlit dashboard, with Prophet forecasts and preventive-maintenance alerts.

## Como funciona

1. **Simulação** (`iot.py`): gera leituras aleatórias de corrente, temperatura e umidade, monta mensagens de telemetria com o SDK do Azure IoT Hub e grava as leituras no DuckDB.
2. **Manutenção preventiva**: compara as últimas leituras com faixas de referência e registra na tabela `manutencaoPreventiva` quando um parâmetro sai da faixa (alto ou baixo).
3. **Dashboard** (`plataforma.py`): na barra lateral você escolhe entre parâmetros de corrente, de temperatura e manutenções preventivas; os gráficos usam Plotly. A cada 5 segundos o app gera novas leituras e recarrega a página.
4. **Previsão**: o Prophet treina com o histórico recente e mostra a previsão de temperatura e umidade.

## Stack

Python · Streamlit · DuckDB · Prophet · Plotly · pandas · Azure IoT Device SDK

## Como rodar

```bash
pip install streamlit duckdb prophet plotly pandas azure-iot-device
streamlit run plataforma.py
```

O banco `plataforma.duckdb` já vem no repositório com dados de exemplo.

Projeto acadêmico, feito para praticar ingestão de dados, séries temporais e dashboards.
