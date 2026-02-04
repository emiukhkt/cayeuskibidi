# cayeuskibidi
giainhatkhktcapqg
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Tinh Hoa Nhạc Cụ Việt</title>
    <script type="module" src="https://ajax.googleapis.com/ajax/libs/model-viewer/3.4.0/model-viewer.min.js"></script>
    
    <style>
        :root {
            --gold: #d4af37;
            --dark-red: #800000;
            --paper: #f9f4e8;
        }
        body { font-family: 'Segoe UI', sans-serif; margin: 0; background: var(--paper); }
        
        /* Menu điều hướng */
        nav { background: var(--dark-red); display: flex; justify-content: center; position: sticky; top: 0; z-index: 100; }
        nav button {
            background: none; border: none; color: white; padding: 15px 25px;
            cursor: pointer; font-size: 16px; font-weight: bold; transition: 0.3s;
        }
        nav button:hover, nav button.active-nav { background: var(--gold); color: black; }

        .tab-content { display: none; padding: 40px 20px; max-width: 1000px; margin: auto; animation: fadeIn 0.5s; }
        .active-tab { display: block; }

        @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }

        /* Trang chủ: Các nút chọn đàn */
        .instrument-nav { display: flex; gap: 10px; justify-content: center; flex-wrap: wrap; margin-bottom: 30px; }
        .btn-dan {
            padding: 10px 20px; border: 2px solid var(--dark-red); background: white;
            border-radius: 25px; cursor: pointer; font-weight: bold;
        }
        .btn-dan:hover { background: var(--dark-red); color: white; }

        /* Khu vực hiển thị nội dung đàn */
        #display-box { 
            background: white; border-radius: 15px; padding: 30px; 
            box-shadow: 0 10px 30px rgba(0,0,0,0.1); display: none;
        }
        .grid-container { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; }
        @media (max-width: 768px) { .grid-container { grid-template-columns: 1fr; } }

        img.dan-img { width: 100%; border-radius: 10px; border: 3px solid #eee; }
        model-viewer { width: 100%; height: 350px; background: #f0f0f0; border-radius: 10px; }

        h2 { color: var(--dark-red); border-bottom: 2px solid var(--gold); padding-bottom: 10px; }
    </style>
</head>
<body>

<nav>
    <button onclick="openTab('home', this)" class="active-nav">TRANG CHỦ</button>
    <button onclick="openTab('intro', this)">GIỚI THIỆU</button>
    <button onclick="openTab('game', this)">TRÒ CHƠI</button>
    <button onclick="openTab('collection', this)">SƯU TẦM</button>
</nav>

<div id="home" class="tab-content active-tab">
    <h1 style="text-align:center;">Một số đàn dân tộc Việt Nam</h1>
    <div class="instrument-nav">
        <button class="btn-dan" onclick="viewDan('tranh')">Đàn Tranh</button>
        <button class="btn-dan" onclick="viewDan('nhi')">Đàn Nhị</button>
        <button class="btn-dan" onclick="viewDan('day')">Đàn Đáy</button>
        <button class="btn-dan" onclick="viewDan('tamthapluc')">Đàn Tam Thập Lục</button>
        <button class="btn-dan" onclick="viewDan('bau')">Đàn Bầu</button>
    </div>

    <div id="display-box">
        <h2 id="dan-title"></h2>
        <div class="grid-container">
            <div>
                <h3>Hình ảnh thực tế</h3>
                <img id="dan-img" class="dan-img" src="" alt="Hình ảnh đàn">
                <p id="dan-desc" style="text-align:justify; margin-top:15px;"></p>
            </div>
            <div>
                <h3>Mô phỏng 3D</h3>
                <model-viewer id="dan-3d" src="" auto-rotate camera-controls shadow-intensity="1" ar></model-viewer>
                <p style="font-size: 12px; color: #666;">* Dùng chuột để xoay, lăn chuột để phóng to mô hình 3D.</p>
            </div>
        </div>
    </div>
</div>

<div id="intro" class="tab-content">
    <h2>Hệ thống Nhạc cụ Dân tộc Việt Nam</h2>
    <h3>Nhạc cụ dây:</h3>

<h0>Đàn tranh – đàn dây nhiều dây plucked, dùng khi độc tấu, hòa tấu, đệm hát.</h0>
<h0>Đàn bầu – đàn độc huyền chỉ có một dây, âm thanh sâu lắng, thường dùng trong hát xẩm.</h0>
<h0>Đàn tỳ bà – đàn dây plucked có xuất xứ từ Trung Quốc nhưng Việt hóa; dùng trong nhạc truyền thống.</h0>
<h0>Đàn đáy – đàn dây ba dây dài nhất do người Việt sáng tạo, thường dùng trong ca trù.</h0>
<h0>Đàn nguyệt – đàn dây hai dây hình trăng, thường dùng trong nhạc cung đình và các dàn nhạc.</h0>
<h0>Đàn nhị / đàn cò – đàn dây vi-ô-lông hai dây, dùng trong dàn nhạc và cải lương.</h0>
<h0>Đàn tam thập lục – đàn dây gõ với 36 dây, dùng để đánh gõ tạo âm thanh.</h0>
<h0>Đàn tam – đàn ba dây có thân bầu da trăn.</h0>
<h0>Đàn sến – đàn dây du nhập và trở thành nhạc cụ truyền thống ở miền Nam.</h0>
<h3>Nhạc cụ khác</h3>

<h0>Đàn gáo – đàn dây có bầu bằng gáo dừa, âm trầm ấm.</h0>

<h0>Đàn T’rưng – nhạc cụ gõ bằng ống tre của vùng Tây Nguyên, tạo âm cao – trầm khác nhau.</h0></p>
</div>

<div id="game" class="tab-content">
    <h2>Thử tài đoán nhạc cụ</h2>
    <div style="border: 2px dashed #ccc; padding: 50px; text-align: center;">
        Tính năng Mini-game đang được phát triển...
    </div>
</div>

<div id="collection" class="tab-content">
    <h2>Sưu tầm các video về nhạc cụ dân tộc </h2>
 <https://www.youtube.com/watch?v=YsYaqev7OIE&list=RDYsYaqev7OIE&start_radio=1&pp=ygUdbmjDoyBuaOG6oWMgY3VuZyDEkcOsbmggaHXhur-gBwE%3D//>
</div>

<script>
    // Dữ liệu nội dung
    const danData = {
        tranh: {
            title: "Đàn Tranh",
            img: "https://nhaccuphongvan.vn/wp-content/uploads/2019/07/z3391216967660_9ef70fe28b69d4cedc6bf3dce18f343f-scaled.jpg",
            model: "", // Thay link file 3D tại đây
            desc: "Đàn Tranh thuộc họ dây, chi gảy. Âm sắc trong trẻo, sáng sủa, thường dùng độc tấu hoặc hòa tấu trong nhạc tài tử, chèo, v.v."
        },
        nhi: {
            title: "Đàn Nhị",
            img: "https://dingdangvietnam.com/cdn/shop/articles/6.png?v=1733910407",
            model: "link-to-your-model/dan_nhi.glb",
            desc: "Đàn Nhị là nhạc cụ cung kéo, có âm thanh biểu cảm giống tiếng người, rất quan trọng trong hát chèo, chầu văn."
        },
        day: {
            title: "Đàn Đáy",
            img: "https://upload.wikimedia.org/wikipedia/commons/4/49/%C4%90%C3%A0n_%C4%91%C3%A1y_Vi%E1%BB%87t_Nam..jpg",
            model: "link-to-your-model/dan_day.glb",
            desc: "Nhạc cụ đặc hữu của Việt Nam với thùng đàn hình thang, cần rất dài, là linh hồn của nghệ thuật Ca trù."
        },
        tamthapluc: {
            title: "Đàn Tam Thập Lục",
            img: "https://upload.wikimedia.org/wikipedia/commons/e/ec/Hammered_dulcimer.JPG",
            model: "link-to-your-model/dan_tam_thap_luc.glb",
            desc: "Nhạc cụ gõ dây có 36 dây, âm thanh rộn ràng, sắc nét, giữ vai trò dẫn dắt trong dàn nhạc dân tộc."
        },
        bau: {
            title: "Đàn Bầu",
            img: "https://upload.wikimedia.org/wikipedia/commons/thumb/6/68/Cmglee_London_Covent_Garden_duxianqin_left.jpg/500px-Cmglee_London_Covent_Garden_duxianqin_left.jpg",
            model: "link-to-your-model/dan_bau.glb",
            desc: "Nhạc cụ độc nhất vô nhị chỉ có một dây nhưng tạo ra âm thanh bồi âm huyền ảo, 'ngọt' như tiếng mẹ ru."
        }
    };

    // Hàm chuyển đổi Thẻ (Tab)
    function openTab(tabId, btn) {
        document.querySelectorAll('.tab-content').forEach(tab => tab.classList.remove('active-tab'));
        document.querySelectorAll('nav button').forEach(b => b.classList.remove('active-nav'));
        
        document.getElementById(tabId).classList.add('active-tab');
        btn.classList.add('active-nav');
    }

    // Hàm hiển thị thông tin Đàn
    function viewDan(id) {
        const item = danData[id];
        document.getElementById('display-box').style.display = 'block';
        document.getElementById('dan-title').innerText = item.title;
        document.getElementById('dan-img').src = item.img;
        document.getElementById('dan-desc').innerText = item.desc;
        document.getElementById('dan-3d').src = item.model;
    }
</script>

</body>
</html>
