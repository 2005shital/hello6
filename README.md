# hello6
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Online Shop</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background: #f2f2f2;
        }
        header {
            background: #333;
            color: white;
            padding: 15px;
            text-align: center;
        }
        .container {
            display: flex;
            flex-wrap: wrap;
            justify-content: center;
            padding: 20px;
        }
        .product {
            background: white;
            width: 250px;
            margin: 15px;
            padding: 15px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            text-align: center;
        }
        .product img {
            width: 100%;
            border-radius: 5px;
        }
        .product button {
            background: #28a745;
            color: white;
            border: none;
            padding: 10px 15px;
            border-radius: 5px;
            cursor: pointer;
            margin-top: 10px;
        }
        .product button:hover {
            background: #218838;
        }
    </style>
</head>
<body>

<header>
    <h1>My Online Shop</h1>
</header>

<div class="container">

    <div class="product">
        <img src="https://encrypted-tbn3.gstatic.com/shopping?q=tbn:ANd9GcQlXQ0dtVZopZttCX_9bFMX8nG1l094FOWW-k-kG2FULQ6rFHpFyeYUZK0SPPbpgPYrBj9kRKiI0enncG8_HJ7UqTGYQdkVV2LsR4EXL3VbzWAw4E-YlmDpPzf0">
        <h3>Product 1</h3>
        <p>Price: $20</p>
        <button>Add to Cart</button>
    </div>

    <div class="product">
        <img src="https://encrypted-tbn1.gstatic.com/shopping?q=tbn:ANd9GcSkwvfo29kkmGDSSnBHZGdRUorKhpz7h1UZWG7X6zAK6OToe_SVExmv6erH5YR-FwdGTp2ieUMQYw0Mx-OifLms4jLYKlB9Jkbj4MHmzM0d-PO2kRyqZsy4iQ">
        <h3>Product 2</h3>
        <p>Price: $35</p>
        <button>Add to Cart</button>
    </div>

    <div class="product">
        <img src="https://encrypted-tbn2.gstatic.com/shopping?q=tbn:ANd9GcSUexDfFJNL2f-yPPD37XSWSyFCNu5DnipcDmwknO-PxtvWiiOqG2jvIOurfxL_KbK2H3maSSAtAhqB4uqEQqLFD1s823vTeE3bxPtueFuAxz1jaU4vp67v3w">
        <h3>Product 3</h3>
        <p>Price: $50</p>
        <button>Add to Cart</button>
    </div>

</div>

</body>
</html>
