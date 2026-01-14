# CSS-Day-7
<!DOCTYPE html>
<html>
<head>
    <title>Display, Visibility and Overflow</title>

    <style>
        /* Buttons Display Types */
        .block-btn {
            display: block;
            margin-bottom: 10px;
        }

        .inline-btn {
            display: inline;
        }

        .inline-block-btn {
            display: inline-block;
            margin-left: 10px;
        }

        /* Paragraph Visibility */
        .hidden-text {
            visibility: hidden;
        }

        .none-text {
            display: none;
        }

        /* Overflow Container */
        .box {
            width: 200px;
            height: 80px;
            border: 2px solid black;
            margin-top: 10px;
        }

        .overflow-visible { overflow: visible; }
        .overflow-hidden { overflow: hidden; }
        .overflow-scroll { overflow: scroll; }
        .overflow-auto { overflow: auto; }
    </style>
</head>

<body>

    <h2>Display Property on Buttons</h2>

    <button class="block-btn">Block Button</button>

    <button class="inline-btn">Inline Button</button>
    <button class="inline-block-btn">Inline-Block Button</button>

    <hr>

    <h2>Visibility vs Display</h2>

    <p>This paragraph is visible.</
