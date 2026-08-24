
<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Robô Simulador Bitcoin - BTC/USDT</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #121212;
            color: #e0e0e0;
            margin: 0;
            padding: 20px;
            text-align: center;
        }
        h1 {
            color: #f3ba2f;
            font-size: 22px;
            margin-bottom: 5px;
        }
        .subtitle {
            font-size: 13px;
            color: #888;
            margin-bottom: 20px;
        }
        .container {
            max-width: 450px;
            margin: 0 auto;
            background: #1e1e1e;
            padding: 15px;
            border-radius: 12px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.5);
        }
        .card {
            background: #2a2a2a;
            margin: 10px 0;
            padding: 12px;
            border-radius: 8px;
            font-size: 15px;
            color: #bbb;
        }
        .price {
            font-size: 26px;
            font-weight: bold;
            color: #0ecb81;
            margin-top: 5px;
        }
        .signal {
            font-size: 18px;
            font-weight: bold;
            margin-top: 15px;
            padding: 12px;
            border-radius: 8px;
        }
        .buy { background-color: #0ecb81; color: #000; }
        .sell { background-color: #f6465d; color: #fff; }
        .neutral { background-color: #474d57; color: #fff; }
        
        .aviso {
            background-color: #2c2516;
            border: 1px dashed #f3ba2f;
            color: #f3ba2f;
            font-size: 12px;
            padding: 8px;
            border-radius: 6px;
            margin-top: 15px;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Simulador Robô BTC</h1>
        <div class="subtitle">Estratégia de Média Móvel em Tempo Real (Binance)</div>

        <div class="card">
            Preço Atual do BTC:
            <div id="btc-price" class="price">Carregando...</div>
        </div>

        <div class="card">
            Média Móvel (MA):
            <div id="ma-value" style="font-size: 22px; font-weight: bold; color: #fff; margin-top: 5px;">Calculando...</div>
        </div>

        <div id="signal-box" class="signal neutral">
            Aguardando dados...
        </div>

        <div class="aviso">
            *ATENÇÃO: ESTE É UM SIMULADOR DE TESTE. NENHUM DINHEIRO REAL ESTÁ SENDO NEGOCIADO.
        </div>
    </div>

    <script>
        const prices = [];
        const period = 5; // Período para calcular a média rápida

        async function fetchBitcoinPrice() {
            try {
                const response = await fetch('https://api.binance.com/api/v3/ticker/price?symbol=BTCUSDT');
                const data = await response.json();
                const currentPrice = parseFloat(data.price);

                document.getElementById('btc-price').innerText = `$ ${currentPrice.toLocaleString('en-US', {minimumFractionDigits: 2, maximumFractionDigits: 2})}`;

                // Adiciona o preço no histórico
                prices.push(currentPrice);
                if (prices.length > period) {
                    prices.shift(); // Mantém apenas os últimos preços
                }

                // Calcula a Média Móvel
                if (prices.length === period) {
                    const sum = prices.reduce((a, b) => a + b, 0);
                    const ma = sum / period;

                    document.getElementById('ma-value').innerText = `$ ${ma.toLocaleString('en-US', {minimumFractionDigits: 2, maximumFractionDigits: 2})}`;

                    const signalBox = document.getElementById('signal-box');
                    if (currentPrice > ma) {
                        signalBox.className = 'signal buy';
                        signalBox.innerText = 'SINAL: COMPRA (Tendência de Alta)';
                    } else if (currentPrice < ma) {
                        signalBox.className = 'signal sell';
                        signalBox.innerText = 'SINAL: VENDA (Tendência de Baixa)';
                    } else {
                        signalBox.className = 'signal neutral';
                        signalBox.innerText = 'MERCADO LATERAL';
                    }
                }

            } catch (error) {
                console.error("Erro ao buscar dados da Binance:", error);
                document.getElementById('btc-price').innerText = 'Erro na Conexão';
            }
        }

        // Atualiza automaticamente a cada 3 segundos sozinho
        setInterval(fetchBitcoinPrice, 3000);
        fetchBitcoinPrice();
    </script>

</body>
</html>
