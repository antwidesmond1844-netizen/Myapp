# Myapp<!doctype html>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>My Notes</title>
<link rel="manifest" href="manifest.json">
<link rel="icon" href="icon.svg" type="image/svg+xml">
<meta name="theme-color" content="#0b6e8f">
<body style="font-family:sans-serif;padding:16px">
<h1>My Notes</h1>
<textarea id="n" style="width:100%;height:60vh;font-size:18px"></textarea>
<script>
const n = document.getElementById("n");
n.value = localStorage.getItem("note") || "";
n.oninput = () => localStorage.setItem("note", n.value);
if ("serviceWorker" in navigator) {
  navigator.serviceWorker.register("sw.js");
}
</script>
</body>
