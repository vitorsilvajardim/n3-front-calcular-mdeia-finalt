<!DOCTYPE html>
<html lang="pt-br">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simulador de Média Semestral - FASIPE-VITOR</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <style>
        body {
            background-color: #000000;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #ffffff;
        }
        .container {
            max-width: 600px;
            margin: 2rem auto;
            background: #1a1a1a;
            padding: 2.5rem;
            border-radius: 12px;
            border: 1px solid #d4af37;
            box-shadow: 0 0 20px rgba(212, 175, 55, 0.2);
        }
        h1 {
            color: #d4af37;
            text-align: center;
            font-size: 1.8rem;
            font-weight: bold;
            margin-bottom: 1.5rem;
            text-transform: uppercase;
            letter-spacing: 1px;
        }
        .input-group {
            margin-bottom: 1.25rem;
        }
        label {
            display: block;
            font-weight: 500;
            margin-bottom: 0.5rem;
            color: #e5e7eb;
        }
        input {
            width: 100%;
            padding: 0.75rem;
            background-color: #262626;
            border: 1px solid #404040;
            border-radius: 6px;
            font-size: 1rem;
            color: #ffffff;
            transition: border-color 0.3s;
        }
        input:focus {
            outline: none;
            border-color: #d4af37;
            background-color: #2d2d2d;
        }
        .section-title {
            border-bottom: 1px solid #d4af37;
            margin: 2rem 0 1rem;
            padding-bottom: 0.5rem;
            color: #d4af37;
            font-size: 1.1rem;
            font-weight: bold;
            text-transform: uppercase;
        }
        #resultado {
            margin-top: 2rem;
            padding: 1.5rem;
            border-radius: 8px;
            text-align: center;
            font-weight: bold;
            font-size: 1.1rem;
            transition: all 0.3s;
        }
        /* Cores da pagina */
        .aprovado {
            background-color: rgba(212, 175, 55, 0.1);
            color: #d4af37;
            border: 1px solid #d4af37;
        }
        .reprovado {
            background-color: rgba(239, 68, 68, 0.1);
            color: #ef4444;
            border: 1px solid #ef4444;
        }
        .btn-calcular {
            background-color: #d4af37;
            color: #000000;
            font-weight: bold;
            text-transform: uppercase;
            letter-spacing: 1px;
            width: 100%;
            padding: 1rem;
            border-radius: 6px;
            margin-top: 1.5rem;
            transition: all 0.3s;
        }
        .btn-calcular:hover {
            background-color: #f1c40f;
            transform: translateY(-2px);
            box-shadow: 0 4px 12px rgba(212, 175, 55, 0.4);
        }
        footer {
            text-align: center;
            margin-top: 3rem;
            padding-bottom: 2rem;
            color: #9ca3af;
            font-size: 0.875rem;
        }
    </style>
</head>
<body>

    <div class="container">
        <h1>Simulador de Média Semestral</h1>
        
        <p class="text-sm text-gray-400 mb-6 text-center italic">Disciplina de Front-end Design Engineering - ADS</p>

        <!-- NOTA N1 -->
        <div class="section-title">Avaliação N1</div>
        <div class="input-group">
            <label for="atv1">Atividade 1 (10.0 pts)</label>
            <input type="number" id="atv1" step="0.1" min="0" max="10" placeholder="0.0">
        </div>
        <div class="input-group">
            <label for="prova1">Prova 1 (10.0 pts)</label>
            <input type="number" id="prova1" step="0.1" min="0" max="10" placeholder="0.0">
        </div>

        <!-- NOTA N2 -->
        <div class="section-title">Avaliação N2</div>
        <div class="input-group">
            <label for="provaIntegrada">Prova Integrada (10.0 pts)</label>
            <input type="number" id="provaIntegrada" step="0.1" min="0" max="10" placeholder="0.0">
        </div>

        <!-- NOTA N3 -->
        <div class="section-title">Avaliação N3</div>
        <div class="input-group">
            <label for="atv2">Atividade 2 (10.0 pts)</label>
            <input type="number" id="atv2" step="0.1" min="0" max="10" placeholder="0.0">
        </div>
        <div class="input-group">
            <label for="prova2">Prova 2 (10.0 pts)</label>
            <input type="number" id="prova2" step="0.1" min="0" max="10" placeholder="0.0">
        </div>

        <button onclick="calcularMedia()" class="btn-calcular">
            Calcular Média
        </button>

        <div id="resultado"></div>
    </div>

    <footer>
        <p>Desenvolvido por Vitor Silva Jardim </p>
    </footer>

    <script>
        function calcularMedia() {
            // Captura dos valores
            const atv1 = parseFloat(document.getElementById('atv1').value);
            const prova1 = parseFloat(document.getElementById('prova1').value);
            const n2 = parseFloat(document.getElementById('provaIntegrada').value);
            const atv2 = parseFloat(document.getElementById('atv2').value);
            const prova2 = parseFloat(document.getElementById('prova2').value);

            const resultadoDiv = document.getElementById('resultado');

            // Validação de campos (0 a 10)
            const campos = [atv1, prova1, n2, atv2, prova2];
            const todosValidos = campos.every(valor => !isNaN(valor) && valor >= 0 && valor <= 10);

            if (!todosValidos) {
                resultadoDiv.innerHTML = "Atenção: Preencha todas as notas com valores entre 0 e 10.";
                resultadoDiv.className = "reprovado";
                return;
            }

            // Cálculos N1, N3 e Média Semestral
            const n1 = (atv1 + prova1) / 2;
            const n3 = (atv2 + prova2) / 2;
            const mediaFinal = (n1 + n2 + n3) / 3;

            // Lógica de Aprovação
            let status = "";
            let classeCss = "";

            if (mediaFinal >= 7.0) {
                status = "Aprovado";
                classeCss = "aprovado";
            } else {
                status = "Reprovado";
                classeCss = "reprovado";
            }

            // Exibição do resultado
            resultadoDiv.innerHTML = `
                <div class="grid grid-cols-2 gap-2 text-sm mb-4 opacity-80">
                    <p>Média N1: ${n1.toFixed(1)}</p>
                    <p>Média N3: ${n3.toFixed(1)}</p>
                </div>
                <div class="text-2xl mb-1">Média Final: ${mediaFinal.toFixed(2)}</div>
                <div class="text-xl font-black uppercase tracking-widest">${status}</div>
            `;
            resultadoDiv.className = classeCss;
        }
    </script>
</body>
</html>
