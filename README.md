<!DOCTYPE html>
<html lang="fa" dir="rtl">
<head>
    <meta charset="UTF-8">
    <title>نمایش دوربین</title>
    <style>
        body {
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            background-color: #222;
        }
        video {
            width: 80%;
            max-width: 600px;
            border: 5px solid white;
            border-radius: 10px;
        }
    </style>
</head>
<body>

    <video id="video" autoplay playsinline></video>

    <script>
        async function startCamera() {
            try {
                // درخواست دسترسی به دوربین
                const stream = await navigator.mediaDevices.getUserMedia({ video: true });
                const videoElement = document.getElementById('video');
                videoElement.srcObject = stream;
            } catch (err) {
                alert("خطا در دسترسی به دوربین: لطفاً اجازه دسترسی را صادر کنید.");
                console.error("Error accessing camera: ", err);
            }
        }

        // اجرای تابع هنگام لود شدن صفحه
        window.onload = startCamera;
    </script>
</body>
</html>
