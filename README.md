# AWORA
World search engine
AWORA
AI-powered universal search for web, images, videos, movies, and ads,plain AWORA dragon passing through a MS when it passes through each other logo coloured golden releasing a blue blast,animated search bar changing color every ten seconds.<!doctype html>
<html lang="en">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>AWORA</title>
  <style>
    body{margin:0;min-height:100vh;display:grid;place-items:center;
      background:radial-gradient(circle,#fff,#dfeaff);font-family:Arial;text-align:center}
    main{width:min(700px,calc(100% - 32px))}
    h1{font-size:72px;color:#f5b942;margin:0 0 30px}
    form{display:flex;padding:8px;background:#fff;border-radius:40px;
      box-shadow:0 10px 30px #b6bfd3}
    input{flex:1;min-width:0;border:0;outline:0;padding:14px;font-size:18px}
    button{border:0;border-radius:30px;padding:12px 22px;color:#fff;
      font-weight:bold;background:linear-gradient(135deg,#f5b942,#57c9ff)}
  </style>
</head>
<body>
  <main>
    <h1>AWORA</h1>
    <form id="search">
      <input id="query" type="search" placeholder="Search the web…" autofocus>
      <button type="submit">Search</button>
    </form>
  </main>
  <script>
    document.getElementById("search").onsubmit=e=>{
      e.preventDefault();
      const q=document.getElementById("query").value.trim();
      if(q)location.href="https://www.google.com/search?q="+encodeURIComponent(q);
    };
  </script>
</body>
</html>