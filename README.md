<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>FLOW COFFEE BAR - Carta</title>
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Baloo+2:wght@400;700&display=swap');

        body {
            font-family: 'Baloo 2', cursive;
            background-color: #a0d8ef; /* Azul claro del PDF */
            color: #333;
            margin: 0;
            padding: 20px;
        }

        .container {
            max-width: 800px;
            margin: 0 auto;
            background-color: #ffffff;
            border-radius: 15px;
            padding: 20px 40px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        header {
            text-align: center;
            margin-bottom: 40px;
            border-bottom: 3px dashed #f7b3c8;
            padding-bottom: 20px;
        }

        header h1 {
            font-size: 3.5em;
            color: #f7b3c8; /* Rosa del PDF */
            text-shadow: 2px 2px 0 #3b508a; /* Sombra azul oscuro */
            margin: 0;
        }

        header p {
            font-size: 1.5em;
            color: #3b508a;
            margin: 0;
        }

        .menu-section {
            margin-bottom: 40px;
        }

        .menu-section h2 {
            font-size: 2.5em;
            color: #3b508a;
            text-align: center;
            margin-bottom: 20px;
        }

        .menu-item {
            display: flex;
            justify-content: space-between;
            align-items: flex-start;
            margin-bottom: 15px;
            font-size: 1.2em;
        }

        .item-details {
            max-width: 75%;
        }
        
        .item-details .item-name {
            font-weight: 700;
            color: #333;
        }

        .item-details .item-description {
            font-size: 0.8em;
            color: #666;
            padding-left: 10px;
        }

        .item-price {
            font-weight: 700;
            color: #3b508a;
        }
    </style>
</head>
<body>

    <div class="container">
        <header>
            <h1>FLOW</h1>
            <p>COFFEE BAR</p>
        </header>

        <main>
            <div class="menu-section">
                <div class="menu-section">
                    <h2>CAFÉ</h2>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">ESPRESSO</span></div>
                        <div class="item-price">$2200</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">AMERICANO</span></div>
                        <div class="item-price">$2200</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">CAFÉ DEL DIA</span></div>
                        <div class="item-price">$2000</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">FILTRADO</span></div>
                        <div class="item-price">$3000</div>
                    </div>
                </div>

                <div class="menu-section">
                    <h2>ESPRESSO + LECHE</h2>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">FLATWHITE</span></div>
                        <div class="item-price">$2600</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">CAPUCCINO</span></div>
                        <div class="item-price">$2800</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">LATTE</span></div>
                        <div class="item-price">$3000</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">MOCA</span></div>
                        <div class="item-price">$3200</div>
                    </div>
                </div>

                <div class="menu-section">
                    <h2>TECITO Y MÁS</h2>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">TÉ</span></div>
                        <div class="item-price">$2000</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">MATCHA</span></div>
                        <div class="item-price">$2500</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">MATCHA LATTE</span></div>
                        <div class="item-price">$3200</div>
                    </div>
                     <div class="menu-item">
                        <div class="item-details"><span class="item-name">CHAI LATTE</span></div>
                        <div class="item-price">$3000</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">CHOCO CALIENTE</span></div>
                        <div class="item-price">$3200</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">LECHE CON PLÁTANO</span></div>
                        <div class="item-price">$2000</div>
                    </div>
                </div>

                <div class="menu-section">
                    <h2>CON HIELO</h2>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">ESPRESSO TONIC</span></div>
                        <div class="item-price">$3500</div>
                    </div>
                     <div class="menu-item">
                        <div class="item-details"><span class="item-name">ESPRESSO GINGER</span></div>
                        <div class="item-price">$3500</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">ICED LATTE</span></div>
                        <div class="item-price">$3100</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">ICED MATCHA LATTE</span></div>
                        <div class="item-price">$3200</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">MATCHA TONIC</span></div>
                        <div class="item-price">$3500</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">MILKSHAKE</span></div>
                        <div class="item-price">$2500</div>
                    </div>
                </div>
            </div>

            <div class="menu-section">
                <div class="menu-section">
                    <h2>DULCE</h2>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">NY COOKIE</span></div>
                        <div class="item-price">$2500</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">BROWNIE</span></div>
                        <div class="item-price">$2500</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details"><span class="item-name">ALFAJORES</span></div>
                        <div class="item-price">$2000</div>
                    </div>
                </div>

                <div class="menu-section">
                    <h2>SALADO</h2>
                    <div class="menu-item">
                        <div class="item-details">
                            <div class="item-name">SANDWICH JAMON Y QUESO</div>
                            <div class="item-description">(SHOKUPAN, QUESO Y JAMON)</div>
                        </div>
                        <div class="item-price">$3000</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details">
                            <div class="item-name">SANDWICH QUESO CHAMPIÑON</div>
                            <div class="item-description">(SHOKUPAN, DOBLE QUESO Y CHAMPI SALTEADO)</div>
                        </div>
                        <div class="item-price">$3500</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details">
                            <div class="item-name">TOSTADAS PALTA Y CHERRY</div>
                            <div class="item-description">(PAN DE MASA MADRE, PALTA Y CHERRY ASADO)</div>
                        </div>
                        <div class="item-price">$4000</div>
                    </div>
                    <div class="menu-item">
                        <div class="item-details">
                             <div class="item-name">CROISSANT JAMON Y QUESO</div>
                        </div>
                        <div class="item-price">$3700</div>
                    </div>
                </div>
            </div>
        </main>
    </div>

</body>
</html>
