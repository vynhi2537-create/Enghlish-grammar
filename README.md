# Enghlish-grammar
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Học Ngữ Pháp Tiếng Anh</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            min-height: 100vh;
            padding: 20px;
            line-height: 1.6;
        }
        
        .container {
            max-width: 1200px;
            margin: 0 auto;
            background: white;
            border-radius: 15px;
            box-shadow: 0 10px 30px rgba(0,0,0,0.3);
            overflow: hidden;
        }
        
        header {
            background: linear-gradient(135deg, #2c3e50 0%, #3498db 100%);
            color: white;
            padding: 25px;
            text-align: center;
        }
        
        h1 {
            font-size: 2.2em;
            margin-bottom: 10px;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }
        
        .subtitle {
            font-size: 1.1em;
            opacity: 0.9;
            font-weight: 300;
        }
        
        .tabs {
            display: flex;
            background: #34495e;
            flex-wrap: wrap;
        }
        
        .tab-button {
            padding: 15px 20px;
            background: none;
            color: white;
            border: none;
            cursor: pointer;
            font-size: 14px;
            transition: all 0.3s ease;
            font-weight: 500;
            flex: 1;
            min-width: 120px;
        }
        
        .tab-button:hover {
            background: #3498db;
            transform: translateY(-2px);
        }
        
        .tab-button.active {
            background: #e74c3c;
            font-weight: bold;
        }
        
        .tab-content {
            padding: 25px;
            display: none;
            min-height: 600px;
        }
        
        .tab-content.active {
            display: block;
        }
        
        .chat-container {
            display: flex;
            flex-direction: column;
            height: 600px;
            gap: 15px;
        }
        
        #messages {
            flex: 1;
            overflow-y: auto;
            border: 2px solid #bdc3c7;
            padding: 20px;
            background: #ecf0f1;
            border-radius: 10px;
            display: flex;
            flex-direction: column;
            gap: 15px;
        }
        
        .input-group {
            display: flex;
            gap: 10px;
        }
        
        #nhapTin {
            flex: 1;
            padding: 15px;
            border: 2px solid #3498db;
            border-radius: 8px;
            font-size: 16px;
            outline: none;
            transition: all 0.3s ease;
            font-family: inherit;
        }
        
        #nhapTin:focus {
            border-color: #e74c3c;
            box-shadow: 0 0 10px rgba(231, 76, 60, 0.3);
        }
        
        button {
            padding: 15px 25px;
            background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
            color: white;
            border: none;
            border-radius: 8px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            font-family: inherit;
        }
        
        button:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(0,0,0,0.2);
        }
        
        .user-message {
            background: linear-gradient(135deg, #3498db 0%, #2980b9 100%);
            color: white;
            padding: 15px 20px;
            border-radius: 18px 18px 5px 18px;
            max-width: 80%;
            align-self: flex-end;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .ai-message {
            background: linear-gradient(135deg, #2ecc71 0%, #27ae60 100%);
            color: white;
            padding: 20px;
            border-radius: 18px 18px 18px 5px;
            max-width: 90%;
            align-self: flex-start;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
        }
        
        .loading {
            color: #7f8c8d;
            font-style: italic;
            padding: 10px;
            align-self: flex-start;
        }
        
        .grammar-rule {
            background: #f39c12;
            color: white;
            padding: 10px 15px;
            border-radius: 8px;
            margin: 10px 0;
            font-weight: bold;
            text-align: center;
        }
        
        .example {
            background: rgba(255,255,255,0.2);
            padding: 12px;
            border-radius: 8px;
            margin: 10px 0;
            border-left: 4px solid #e74c3c;
            font-style: italic;
        }
        
        .note {
            background: #8e44ad;
            color: white;
            padding: 12px;
            border-radius: 8px;
            margin: 10px 0;
            border-left: 4px solid #9b59b6;
        }
        
        .exercise {
            background: #16a085;
            color: white;
            padding: 15px;
            border-radius: 8px;
            margin: 15px 0;
        }
        
        .warning {
            background: #e74c3c;
            color: white;
            padding: 12px;
            border-radius: 8px;
            margin: 10px 0;
            border-left: 4px solid #c0392b;
        }
        
        .comparison {
            background: #3498db;
            color: white;
            padding: 15px;
            border-radius: 8px;
            margin: 15px 0;
        }

        .grammar-table {
            width: 100%;
            border-collapse: collapse;
            margin: 15px 0;
            background: white;
            border-radius: 8px;
            overflow: hidden;
            box-shadow: 0 3px 10px rgba(0,0,0,0.1);
        }
        
        .grammar-table th {
            background: linear-gradient(135deg, #2c3e50 0%, #3498db 100%);
            color: white;
            padding: 12px;
            text-align: left;
            font-weight: bold;
        }
        
        .grammar-table td {
            padding: 12px;
            border-bottom: 1px solid #ecf0f1;
            color: #2c3e50;
        }
        
        .grammar-table tr:nth-child(even) {
            background: #f8f9fa;
        }
        
        .grammar-table tr:hover {
            background: #e8f4f8;
        }

        .flashcard-container {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 20px;
            margin-top: 20px;
        }
        
        .flashcard {
            perspective: 1000px;
            height: 200px;
        }
        
        .flashcard-inner {
            position: relative;
            width: 100%;
            height: 100%;
            transition: transform 0.6s ease;
            transform-style: preserve-3d;
            cursor: pointer;
            border-radius: 15px;
            box-shadow: 0 8px 25px rgba(0,0,0,0.2);
        }
        
        .flashcard-inner.flipped {
            transform: rotateY(180deg);
        }
        
        .flashcard-front,
        .flashcard-back {
            position: absolute;
            width: 100%;
            height: 100%;
            backface-visibility: hidden;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 20px;
            border-radius: 15px;
            text-align: center;
        }
        
        .flashcard-front {
            background: linear-gradient(135deg, #3498db 0%, #2980b9 100%);
            color: white;
            font-weight: bold;
            font-size: 18px;
        }
        
        .flashcard-back {
            background: linear-gradient(135deg, #e74c3c 0%, #c0392b 100%);
            color: white;
            transform: rotateY(180deg);
            font-size: 16px;
            line-height: 1.5;
        }

        ::-webkit-scrollbar {
            width: 8px;
        }
        
        ::-webkit-scrollbar-track {
            background: #ecf0f1;
            border-radius: 10px;
        }
        
        ::-webkit-scrollbar-thumb {
            background: linear-gradient(135deg, #3498db 0%, #2980b9 100%);
            border-radius: 10px;
        }
        
        ::-webkit-scrollbar-thumb:hover {
            background: #e74c3c;
        }
        
        h3 {
            color: #2c3e50;
            border-bottom: 3px solid #e74c3c;
            padding-bottom: 10px;
            margin: 25px 0 15px 0;
        }
        
        h4 {
            color: #3498db;
            margin: 20px 0 10px 0;
        }
        
        ul, ol {
            margin: 10px 0 10px 25px;
        }
        
        li {
            margin: 8px 0;
            line-height: 1.5;
        }
        
        strong {
            color: #2c3e50;
        }

        .topic-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 15px;
            margin: 20px 0;
        }
        
        .topic-card {
            background: linear-gradient(135deg, #3498db 0%, #2980b9 100%);
            color: white;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
            cursor: pointer;
            transition: all 0.3s ease;
            font-weight: bold;
        }
        
        .topic-card:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.2);
        }

        @media (max-width: 768px) {
            .tabs {
                flex-direction: column;
            }
            
            .tab-button {
                min-width: 100%;
            }
            
            .topic-grid {
                grid-template-columns: 1fr;
            }
            
            .flashcard-container {
                grid-template-columns: 1fr;
            }
            
            h1 {
                font-size: 1.8em;
            }
            
            .chat-container {
                height: 500px;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <header>
            <h1>English Grammar</h1>
            <div class="subtitle">Grammar</div>
        </header>
        
        <div class="tabs">
            <button class="tab-button active" data-tab="chat">💬 Hỏi Đáp</button>
            <button class="tab-button" data-tab="tenses">⏰ 12 Thì</button>
            <button class="tab-button" data-tab="conditionals">🔄 Câu ĐK</button>
            <button class="tab-button" data-tab="passive">🛡️ Bị Động</button>
            <button class="tab-button" data-tab="reported">📢 Tường Thuật</button>
            <button class="tab-button" data-tab="modals">🔧 Động Từ KT</button>
            <button class="tab-button" data-tab="relative">🎯 MĐ Quan Hệ</button>
            <button class="tab-button" data-tab="flashcard">📚 Flashcard</button>
        </div>
        
        <div id="chat" class="tab-content active">
            <div class="chat-container">
                <div id="messages">
                    <div class="ai-message">
                        <strong> AI English </strong><br>
                        Mình có thể giúp gì cho bạn?<br><br>
                        <div class="topic-grid">
                            <div class="topic-card" onclick="askQuestion('12 thì')">⏰ 12 Thì</div>
                            <div class="topic-card" onclick="askQuestion('câu điều kiện')">🔄 Câu ĐK</div>
                            <div class="topic-card" onclick="askQuestion('câu bị động')">🛡️ Bị Động</div>
                            <div class="topic-card" onclick="askQuestion('câu tường thuật')">📢 Tường Thuật</div>
                            <div class="topic-card" onclick="askQuestion('động từ khuyết thiếu')">🔧 ĐT Khuyết Thiếu</div>
                            <div class="topic-card" onclick="askQuestion('mệnh đề quan hệ')">🎯 MĐ Quan Hệ</div>
                        </div>
                    </div>
                </div>
                <div class="input-group">
                    <input type="text" id="nhapTin" placeholder="Hỏi về bất kỳ chủ đề ngữ pháp nào...">
                    <button id="btnGui">Gửi</button>
                </div>
            </div>
        </div>

        <div id="tenses" class="tab-content">
            <div class="ai-message">
                <h3>⏰ TỔNG HỢP 12 THÌ TIẾNG ANH</h3>
                <table class="grammar-table">
                    <tr>
                        <th>Thì</th>
                        <th>Công Thức</th>
                        <th>Cách Dùng</th>
                        <th>Ví Dụ</th>
                    </tr>
                    <tr>
                        <td>Hiện tại đơn</td>
                        <td>S + V(s/es)</td>
                        <td>Thói quen, sự thật</td>
                        <td>I work every day</td>
                    </tr>
                    <tr>
                        <td>Hiện tại tiếp diễn</td>
                        <td>S + am/is/are + V-ing</td>
                        <td>Hành động đang xảy ra</td>
                        <td>I am studying now</td>
                    </tr>
                    <tr>
                        <td>Hiện tại hoàn thành</td>
                        <td>S + have/has + V3</td>
                        <td>Hành động vừa xảy ra</td>
                        <td>I have finished my work</td>
                    </tr>
                    <tr>
                        <td>Hiện tại HT tiếp diễn</td>
                        <td>S + have/has been + V-ing</td>
                        <td>Hành động kéo dài</td>
                        <td>I have been waiting for 2 hours</td>
                    </tr>
                    <tr>
                        <td>Quá khứ đơn</td>
                        <td>S + V2/ed</td>
                        <td>Hành động đã kết thúc</td>
                        <td>I went to school yesterday</td>
                    </tr>
                    <tr>
                        <td>Quá khứ tiếp diễn</td>
                        <td>S + was/were + V-ing</td>
                        <td>Hành động đang xảy ra trong QK</td>
                        <td>I was sleeping when he called</td>
                    </tr>
                    <tr>
                        <td>Quá khứ hoàn thành</td>
                        <td>S + had + V3</td>
                        <td>Hành động trước 1 thời điểm QK</td>
                        <td>I had finished before he arrived</td>
                    </tr>
                    <tr>
                        <td>Quá khứ HT tiếp diễn</td>
                        <td>S + had been + V-ing</td>
                        <td>Hành động kéo dài đến 1 thời điểm QK</td>
                        <td>I had been working for 5 hours</td>
                    </tr>
                    <tr>
                        <td>Tương lai đơn</td>
                        <td>S + will + V</td>
                        <td>Hành động sẽ xảy ra</td>
                        <td>I will call you tomorrow</td>
                    </tr>
                    <tr>
                        <td>Tương lai tiếp diễn</td>
                        <td>S + will be + V-ing</td>
                        <td>Hành động sẽ đang xảy ra</td>
                        <td>I will be traveling at this time tomorrow</td>
                    </tr>
                    <tr>
                        <td>Tương lai hoàn thành</td>
                        <td>S + will have + V3</td>
                        <td>Hành động sẽ hoàn thành</td>
                        <td>I will have finished by noon</td>
                    </tr>
                    <tr>
                        <td>Tương lai HT tiếp diễn</td>
                        <td>S + will have been + V-ing</td>
                        <td>Hành động kéo dài đến 1 thời điểm TL</td>
                        <td>I will have been working for 10 years</td>
                    </tr>
                </table>
            </div>
        </div>

        <div id="conditionals" class="tab-content">
            <div class="ai-message">
                <h3>🔄 CÂU ĐIỀU KIỆN</h3>
                <h4>Loại 0: Sự thật hiển nhiên</h4>
                <div class="grammar-rule">If + S + V(s/es), S + V(s/es)</div>
                <div class="example">If you heat ice, it melts.</div>
                <h4>Loại 1: Điều kiện có thể xảy ra</h4>
                <div class="grammar-rule">If + S + V(s/es), S + will + V</div>
                <div class="example">If it rains, I will stay at home.</div>
                <h4>Loại 2: Điều kiện không có thật ở hiện tại</h4>
                <div class="grammar-rule">If + S + V2/ed, S + would + V</div>
                <div class="example">If I were you, I would study harder.</div>
                <h4>Loại 3: Điều kiện không có thật ở quá khứ</h4>
                <div class="grammar-rule">If + S + had + V3, S + would have + V3</div>
                <div class="example">If I had known, I would have helped you.</div>
            </div>
        </div>

        <div id="passive" class="tab-content">
            <div class="ai-message">
                <h3>🛡️ CÂU BỊ ĐỘNG</h3>
                <div class="grammar-rule">S + be + V3 + (by O)</div>
                <h4>Quy tắc chuyển đổi:</h4>
                <ul>
                    <li>Tân ngữ chủ động → Chủ ngữ bị động</li>
                    <li>Động từ chủ động → be + V3</li>
                    <li>Chủ ngữ chủ động → by + O</li>
                </ul>
                <div class="example">
                    They build this house → This house is built by them<br>
                    She wrote the letter → The letter was written by her
                </div>
            </div>
        </div>

        <div id="reported" class="tab-content">
            <div class="ai-message">
                <h3>📢 CÂU TƯỜNG THUẬT</h3>
                <h4>Quy tắc lùi thì:</h4>
                <table class="grammar-table">
                    <tr><th>Trực tiếp</th><th>Gián tiếp</th></tr>
                    <tr><td>Present Simple</td><td>Past Simple</td></tr>
                    <tr><td>Present Continuous</td><td>Past Continuous</td></tr>
                    <tr><td>Present Perfect</td><td>Past Perfect</td></tr>
                    <tr><td>Past Simple</td><td>Past Perfect</td></tr>
                    <tr><td>will</td><td>would</td></tr>
                    <tr><td>can</td><td>could</td></tr>
                </table>
            </div>
        </div>

        <div id="modals" class="tab-content">
            <div class="ai-message">
                <h3>🔧 ĐỘNG TỪ KHUYẾT THIẾU</h3>
                <table class="grammar-table">
                    <tr><th>Động từ</th><th>Nghĩa</th><th>Ví dụ</th></tr>
                    <tr><td>can</td><td>có thể</td><td>I can swim</td></tr>
                    <tr><td>could</td><td>có thể</td><td>Could you help me?</td></tr>
                    <tr><td>may</td><td>có thể</td><td>May I go out?</td></tr>
                    <tr><td>must</td><td>phải</td><td>You must study</td></tr>
                    <tr><td>should</td><td>nên</td><td>You should rest</td></tr>
                </table>
            </div>
        </div>

        <div id="relative" class="tab-content">
            <div class="ai-message">
                <h3>🎯 MỆNH ĐỀ QUAN HỆ</h3>
                <table class="grammar-table">
                    <tr><th>Đại từ</th><th>Cách dùng</th><th>Ví dụ</th></tr>
                    <tr><td>who</td><td>Thay cho người</td><td>The man who is standing there</td></tr>
                    <tr><td>which</td><td>Thay cho vật</td><td>The book which is on the table</td></tr>
                    <tr><td>that</td><td>Thay cho cả người và vật</td><td>The car that I bought</td></tr>
                    <tr><td>where</td><td>Chỉ nơi chốn</td><td>The house where I was born</td></tr>
                </table>
            </div>
        </div>

        <div id="flashcard" class="tab-content">
            <div class="input-group">
                <input type="text" id="nhapChuDe" placeholder="Nhập chủ đề (ví dụ: 12 thì, câu điều kiện, từ vựng đời sống...)">
                <button id="btnTaoFlashcard">Tạo Flashcard</button>
            </div>
            <div class="note">Các flashcard có thể tạo: 12 thì, câu điều kiện, từ vựng đời sống, gia đình, thức ăn và đồ uống, nhà cửa và gia đình, du lịch và phương tiện, sức khỏe và cơ thể, thời tiết và mùa, mua sắm và tiền bạc, sở thích và giải trí, công việc và giáo dục, động vật và thiên nhiên. Nếu chủ đề không khớp, sẽ mặc định dùng 12 thì.</div>
            <div id="flashcards" class="flashcard-container"></div>
        </div>
    </div>

    <script>
        const ENGLISH_DATABASE = {
            'thì hiện tại đơn': {
                title: '⏰ THÌ HIỆN TẠI ĐƠN',
                content: `
                    <div class="grammar-rule">S + V(s/es) + O</div>
                    <h4>Cách Dùng:</h4>
                    <ul>
                        <li>Diễn tả thói quen hàng ngày</li>
                        <li>Diễn tả sự thật hiển nhiên</li>
                        <li>Diễn tả lịch trình</li>
                    </ul>
                    <div class="example">
                        I work every day.<br>
                        She works in a bank.<br>
                        The sun rises in the east.
                    </div>
                `
            },
            'thì hiện tại tiếp diễn': {
                title: '⚡ THÌ HIỆN TẠI TIẾP DIỄN',
                content: `
                    <div class="grammar-rule">S + am/is/are + V-ing + O</div>
                    <h4>Cách Dùng:</h4>
                    <ul>
                        <li>Hành động đang xảy ra</li>
                        <li>Hành động tạm thời</li>
                        <li>Kế hoạch tương lai</li>
                    </ul>
                    <div class="example">
                        I am studying English now.<br>
                        She is watching TV.<br>
                        They are coming tomorrow.
                    </div>
                `
            },
            '12 thì': {
                title: '⏰ TỔNG HỢP 12 THÌ TIẾNG ANH',
                content: `
                    <table class="grammar-table">
                        <tr>
                            <th>Thì</th>
                            <th>Công Thức</th>
                            <th>Cách Dùng</th>
                            <th>Ví Dụ</th>
                        </tr>
                        <tr>
                            <td>Hiện tại đơn</td>
                            <td>S + V(s/es)</td>
                            <td>Thói quen, sự thật</td>
                            <td>I work every day</td>
                        </tr>
                        <tr>
                            <td>Hiện tại tiếp diễn</td>
                            <td>S + am/is/are + V-ing</td>
                            <td>Hành động đang xảy ra</td>
                            <td>I am studying now</td>
                        </tr>
                        <tr>
                            <td>Hiện tại hoàn thành</td>
                            <td>S + have/has + V3</td>
                            <td>Hành động vừa xảy ra</td>
                            <td>I have finished my work</td>
                        </tr>
                        <tr>
                            <td>Hiện tại HT tiếp diễn</td>
                            <td>S + have/has been + V-ing</td>
                            <td>Hành động kéo dài</td>
                            <td>I have been waiting for 2 hours</td>
                        </tr>
                        <tr>
                            <td>Quá khứ đơn</td>
                            <td>S + V2/ed</td>
                            <td>Hành động đã kết thúc</td>
                            <td>I went to school yesterday</td>
                        </tr>
                        <tr>
                            <td>Quá khứ tiếp diễn</td>
                            <td>S + was/were + V-ing</td>
                            <td>Hành động đang xảy ra trong QK</td>
                            <td>I was sleeping when he called</td>
                        </tr>
                        <tr>
                            <td>Quá khứ hoàn thành</td>
                            <td>S + had + V3</td>
                            <td>Hành động trước 1 thời điểm QK</td>
                            <td>I had finished before he arrived</td>
                        </tr>
                        <tr>
                            <td>Quá khứ HT tiếp diễn</td>
                            <td>S + had been + V-ing</td>
                            <td>Hành động kéo dài đến 1 thời điểm QK</td>
                            <td>I had been working for 5 hours</td>
                        </tr>
                        <tr>
                            <td>Tương lai đơn</td>
                            <td>S + will + V</td>
                            <td>Hành động sẽ xảy ra</td>
                            <td>I will call you tomorrow</td>
                        </tr>
                        <tr>
                            <td>Tương lai tiếp diễn</td>
                            <td>S + will be + V-ing</td>
                            <td>Hành động sẽ đang xảy ra</td>
                            <td>I will be traveling at this time tomorrow</td>
                        </tr>
                        <tr>
                            <td>Tương lai hoàn thành</td>
                            <td>S + will have + V3</td>
                            <td>Hành động sẽ hoàn thành</td>
                            <td>I will have finished by noon</td>
                        </tr>
                        <tr>
                            <td>Tương lai HT tiếp diễn</td>
                            <td>S + will have been + V-ing</td>
                            <td>Hành động kéo dài đến 1 thời điểm TL</td>
                            <td>I will have been working for 10 years</td>
                        </tr>
                    </table>
                `
            },
            'câu điều kiện': {
                title: '🔄 CÂU ĐIỀU KIỆN',
                content: `
                    <h4>Loại 0: Sự thật hiển nhiên</h4>
                    <div class="grammar-rule">If + S + V(s/es), S + V(s/es)</div>
                    <div class="example">If you heat ice, it melts.</div>
                    <h4>Loại 1: Điều kiện có thể xảy ra</h4>
                    <div class="grammar-rule">If + S + V(s/es), S + will + V</div>
                    <div class="example">If it rains, I will stay at home.</div>
                    <h4>Loại 2: Điều kiện không có thật ở hiện tại</h4>
                    <div class="grammar-rule">If + S + V2/ed, S + would + V</div>
                    <div class="example">If I were you, I would study harder.</div>
                    <h4>Loại 3: Điều kiện không có thật ở quá khứ</h4>
                    <div class="grammar-rule">If + S + had + V3, S + would have + V3</div>
                    <div class="example">If I had known, I would have helped you.</div>
                `
            },
            'câu bị động': {
                title: '🛡️ CÂU BỊ ĐỘNG',
                content: `
                    <div class="grammar-rule">S + be + V3 + (by O)</div>
                    <h4>Quy tắc chuyển đổi:</h4>
                    <ul>
                        <li>Tân ngữ chủ động → Chủ ngữ bị động</li>
                        <li>Động từ chủ động → be + V3</li>
                        <li>Chủ ngữ chủ động → by + O</li>
                    </ul>
                    <div class="example">
                        They build this house → This house is built by them<br>
                        She wrote the letter → The letter was written by her
                    </div>
                `
            },
            'câu tường thuật': {
                title: '📢 CÂU TƯỜNG THUẬT',
                content: `
                    <h4>Quy tắc lùi thì:</h4>
                    <table class="grammar-table">
                        <tr><th>Trực tiếp</th><th>Gián tiếp</th></tr>
                        <tr><td>Present Simple</td><td>Past Simple</td></tr>
                        <tr><td>Present Continuous</td><td>Past Continuous</td></tr>
                        <tr><td>Present Perfect</td><td>Past Perfect</td></tr>
                        <tr><td>Past Simple</td><td>Past Perfect</td></tr>
                        <tr><td>will</td><td>would</td></tr>
                        <tr><td>can</td><td>could</td></tr>
                    </table>
                `
            },
            'động từ khuyết thiếu': {
                title: '🔧 ĐỘNG TỪ KHUYẾT THIẾU',
                content: `
                    <table class="grammar-table">
                        <tr><th>Động từ</th><th>Nghĩa</th><th>Ví dụ</th></tr>
                        <tr><td>can</td><td>có thể</td><td>I can swim</td></tr>
                        <tr><td>could</td><td>có thể</td><td>Could you help me?</td></tr>
                        <tr><td>may</td><td>có thể</td><td>May I go out?</td></tr>
                        <tr><td>must</td><td>phải</td><td>You must study</td></tr>
                        <tr><td>should</td><td>nên</td><td>You should rest</td></tr>
                    </table>
                `
            },
            'mệnh đề quan hệ': {
                title: '🎯 MỆNH ĐỀ QUAN HỆ',
                content: `
                    <table class="grammar-table">
                        <tr><th>Đại từ</th><th>Cách dùng</th><th>Ví dụ</th></tr>
                        <tr><td>who</td><td>Thay cho người</td><td>The man who is standing there</td></tr>
                        <tr><td>which</td><td>Thay cho vật</td><td>The book which is on the table</td></tr>
                        <tr><td>that</td><td>Thay cho cả người và vật</td><td>The car that I bought</td></tr>
                        <tr><td>where</td><td>Chỉ nơi chốn</td><td>The house where I was born</td></tr>
                    </table>
                `
            },
            'default': {
                title: '📚 TỔNG HỢP NGỮ PHÁP',
                content: `
                    <p>Chào bạn! Tôi có thể giải thích tất cả chủ đề ngữ pháp và trả lời câu hỏi yes/no đơn giản:</p>
                    <div class="topic-grid">
                        <div class="topic-card" onclick="askQuestion('12 thì')">⏰ 12 Thì</div>
                        <div class="topic-card" onclick="askQuestion('câu điều kiện')">🔄 Câu ĐK</div>
                        <div class="topic-card" onclick="askQuestion('câu bị động')">🛡️ Bị Động</div>
                        <div class="topic-card" onclick="askQuestion('câu tường thuật')">📢 Tường Thuật</div>
                    </div>
                    <p>Ví dụ câu hỏi yes/no: "Is the sky blue?" - Yes, it is.</p>
                `
            }
        };

        const FLASHCARD_DATA = {
            '12 thì': [
                { front: "Hiện tại đơn (Present Simple)?", back: "Công thức: S + V(s/es) - Cách dùng: Thói quen, sự thật - Ví dụ: I work every day." },
                { front: "Hiện tại tiếp diễn (Present Continuous)?", back: "Công thức: S + am/is/are + V-ing - Cách dùng: Hành động đang xảy ra - Ví dụ: I am studying now." },
                { front: "Hiện tại hoàn thành (Present Perfect)?", back: "Công thức: S + have/has + V3 - Cách dùng: Hành động vừa xảy ra - Ví dụ: I have finished my work." },
                { front: "Hiện tại hoàn thành tiếp diễn (Present Perfect Continuous)?", back: "Công thức: S + have/has been + V-ing - Cách dùng: Hành động kéo dài - Ví dụ: I have been waiting for 2 hours." },
                { front: "Quá khứ đơn (Past Simple)?", back: "Công thức: S + V2/ed - Cách dùng: Hành động đã kết thúc - Ví dụ: I went to school yesterday." },
                { front: "Quá khứ tiếp diễn (Past Continuous)?", back: "Công thức: S + was/were + V-ing - Cách dùng: Hành động đang xảy ra trong quá khứ - Ví dụ: I was sleeping when he called." },
                { front: "Quá khứ hoàn thành (Past Perfect)?", back: "Công thức: S + had + V3 - Cách dùng: Hành động trước một thời điểm quá khứ - Ví dụ: I had finished before he arrived." },
                { front: "Quá khứ hoàn thành tiếp diễn (Past Perfect Continuous)?", back: "Công thức: S + had been + V-ing - Cách dùng: Hành động kéo dài đến một thời điểm quá khứ - Ví dụ: I had been working for 5 hours." },
                { front: "Tương lai đơn (Future Simple)?", back: "Công thức: S + will + V - Cách dùng: Hành động sẽ xảy ra - Ví dụ: I will call you tomorrow." },
                { front: "Tương lai tiếp diễn (Future Continuous)?", back: "Công thức: S + will be + V-ing - Cách dùng: Hành động sẽ đang xảy ra - Ví dụ: I will be traveling at this time tomorrow." },
                { front: "Tương lai hoàn thành (Future Perfect)?", back: "Công thức: S + will have + V3 - Cách dùng: Hành động sẽ hoàn thành - Ví dụ: I will have finished by noon." },
                { front: "Tương lai hoàn thành tiếp diễn (Future Perfect Continuous)?", back: "Công thức: S + will have been + V-ing - Cách dùng: Hành động kéo dài đến một thời điểm tương lai - Ví dụ: I will have been working for 10 years." }
            ],
            'câu điều kiện': [
                { front: "Câu ĐK loại 0?", back: "Công thức: If + S + V(s/es), S + V(s/es) - Cách dùng: Sự thật hiển nhiên - Ví dụ: If you heat ice, it melts." },
                { front: "Câu ĐK loại 1?", back: "Công thức: If + S + V(s/es), S + will + V - Cách dùng: Có thể xảy ra - Ví dụ: If it rains, I will stay at home." },
                { front: "Câu ĐK loại 2?", back: "Công thức: If + S + V2/ed, S + would + V - Cách dùng: Không có thật ở hiện tại - Ví dụ: If I were you, I would study harder." },
                { front: "Câu ĐK loại 3?", back: "Công thức: If + S + had + V3, S + would have + V3 - Cách dùng: Không có thật ở quá khứ - Ví dụ: If I had known, I would have helped you." }
            ],
            'từ vựng đời sống': [
                { front: "Family?", back: "Gia đình - Ví dụ: My family has four members." },
                { front: "Friend?", back: "Bạn bè - Ví dụ: He is my best friend." },
                { front: "Work?", back: "Công việc - Ví dụ: I go to work every day." },
                { front: "School?", back: "Trường học - Ví dụ: She studies at school." },
                { front: "Food?", back: "Thức ăn - Ví dụ: I like Vietnamese food." },
                { front: "Drink?", back: "Đồ uống - Ví dụ: Coffee is my favorite drink." },
                { front: "House?", back: "Nhà - Ví dụ: Our house is big." },
                { front: "Travel?", back: "Du lịch - Ví dụ: I love to travel." },
                { front: "Health?", back: "Sức khỏe - Ví dụ: Exercise for good health." },
                { front: "Weather?", back: "Thời tiết - Ví dụ: The weather is sunny today." },
                { front: "Shopping?", back: "Mua sắm - Ví dụ: I go shopping on weekends." },
                { front: "Hobby?", back: "Sở thích - Ví dụ: Reading is my hobby." },
                { front: "City?", back: "Thành phố - Ví dụ: Hanoi is a big city." },
                { front: "Country?", back: "Quốc gia - Ví dụ: Vietnam is my country." },
                { front: "Time?", back: "Thời gian - Ví dụ: What time is it?" },
                { front: "Money?", back: "Tiền bạc - Ví dụ: I need some money." },
                { front: "Book?", back: "Sách - Ví dụ: I read a book every night." },
                { front: "Movie?", back: "Phim - Ví dụ: Let's watch a movie." },
                { front: "Music?", back: "Âm nhạc - Ví dụ: I listen to music." },
                { front: "Sport?", back: "Thể thao - Ví dụ: I play sport." },
                { front: "Holiday?", back: "Kỳ nghỉ - Ví dụ: I go on holiday." },
                { front: "Party?", back: "Bữa tiệc - Ví dụ: It's a birthday party." },
                { front: "Computer?", back: "Máy tính - Ví dụ: I use a computer." },
                { front: "Phone?", back: "Điện thoại - Ví dụ: Call me on my phone." },
                { front: "Internet?", back: "Internet - Ví dụ: I surf the internet." },
                { front: "Email?", back: "Email - Ví dụ: Send me an email." },
                { front: "Message?", back: "Tin nhắn - Ví dụ: I got your message." },
                { front: "Meeting?", back: "Cuộc họp - Ví dụ: We have a meeting." },
                { front: "Plan?", back: "Kế hoạch - Ví dụ: What's your plan?" },
                { front: "Idea?", back: "Ý tưởng - Ví dụ: That's a good idea." },
                { front: "Problem?", back: "Vấn đề - Ví dụ: I have a problem." },
                { front: "Solution?", back: "Giải pháp - Ví dụ: Find a solution." }
            ],
            'gia đình': [
                { front: "Mother?", back: "Mẹ - Ví dụ: My mother cooks dinner." },
                { front: "Father?", back: "Bố - Ví dụ: My father drives to work." },
                { front: "Brother?", back: "Anh/em trai - Ví dụ: My brother plays football." },
                { front: "Sister?", back: "Chị/em gái - Ví dụ: My sister likes music." },
                { front: "Grandmother?", back: "Bà nội/ngoại - Ví dụ: My grandmother tells stories." },
                { front: "Grandfather?", back: "Ông nội/ngoại - Ví dụ: My grandfather reads newspapers." },
                { front: "Uncle?", back: "Chú/bác - Ví dụ: My uncle lives in the city." },
                { front: "Aunt?", back: "Cô/dì - Ví dụ: My aunt bakes cakes." },
                { front: "Cousin?", back: "Anh chị em họ - Ví dụ: My cousin visits us." },
                { front: "Wife?", back: "Vợ - Ví dụ: My wife is a teacher." },
                { front: "Husband?", back: "Chồng - Ví dụ: My husband works hard." },
                { front: "Son?", back: "Con trai - Ví dụ: My son plays games." },
                { front: "Daughter?", back: "Con gái - Ví dụ: My daughter draws pictures." },
                { front: "Parents?", back: "Bố mẹ - Ví dụ: My parents love me." },
                { front: "Siblings?", back: "Anh chị em - Ví dụ: I have two siblings." }
            ],
            'thức ăn và đồ uống': [
                { front: "Apple?", back: "Quả táo - Ví dụ: I eat an apple every day." },
                { front: "Banana?", back: "Quả chuối - Ví dụ: Bananas are yellow." },
                { front: "Bread?", back: "Bánh mì - Ví dụ: I like fresh bread." },
                { front: "Rice?", back: "Cơm - Ví dụ: Rice is a staple food." },
                { front: "Chicken?", back: "Thịt gà - Ví dụ: Grilled chicken is tasty." },
                { front: "Fish?", back: "Cá - Ví dụ: I cook fish for dinner." },
                { front: "Vegetable?", back: "Rau củ - Ví dụ: Eat more vegetables." },
                { front: "Water?", back: "Nước - Ví dụ: Drink water daily." },
                { front: "Coffee?", back: "Cà phê - Ví dụ: I drink coffee in the morning." },
                { front: "Tea?", back: "Trà - Ví dụ: Green tea is healthy." },
                { front: "Milk?", back: "Sữa - Ví dụ: Children drink milk." },
                { front: "Juice?", back: "Nước ép - Ví dụ: Orange juice is fresh." },
                { front: "Soup?", back: "Súp - Ví dụ: Hot soup in winter." },
                { front: "Salad?", back: "Salad - Ví dụ: I make vegetable salad." },
                { front: "Cake?", back: "Bánh ngọt - Ví dụ: Birthday cake." }
            ],
            'nhà cửa và gia đình': [
                { front: "Door?", back: "Cửa - Ví dụ: Open the door." },
                { front: "Window?", back: "Cửa sổ - Ví dụ: Close the window." },
                { front: "Kitchen?", back: "Nhà bếp - Ví dụ: Cook in the kitchen." },
                { front: "Bedroom?", back: "Phòng ngủ - Ví dụ: Sleep in the bedroom." },
                { front: "Living room?", back: "Phòng khách - Ví dụ: Watch TV in the living room." },
                { front: "Bathroom?", back: "Phòng tắm - Ví dụ: Take a shower in the bathroom." },
                { front: "Table?", back: "Bàn - Ví dụ: Eat at the table." },
                { front: "Chair?", back: "Ghế - Ví dụ: Sit on the chair." },
                { front: "Bed?", back: "Giường - Ví dụ: Lie on the bed." },
                { front: "Lamp?", back: "Đèn - Ví dụ: Turn on the lamp." },
                { front: "Sofa?", back: "Ghế sofa - Ví dụ: Relax on the sofa." },
                { front: "Fridge?", back: "Tủ lạnh - Ví dụ: Put food in the fridge." },
                { front: "Oven?", back: "Lò nướng - Ví dụ: Bake in the oven." },
                { front: "Mirror?", back: "Gương - Ví dụ: Look in the mirror." },
                { front: "Closet?", back: "Tủ quần áo - Ví dụ: Hang clothes in the closet." }
            ],
            'du lịch và phương tiện': [
                { front: "Car?", back: "Xe hơi - Ví dụ: Drive a car." },
                { front: "Bus?", back: "Xe buýt - Ví dụ: Take the bus to work." },
                { front: "Train?", back: "Tàu hỏa - Ví dụ: Travel by train." },
                { front: "Plane?", back: "Máy bay - Ví dụ: Fly on a plane." },
                { front: "Bicycle?", back: "Xe đạp - Ví dụ: Ride a bicycle." },
                { front: "Hotel?", back: "Khách sạn - Ví dụ: Stay in a hotel." },
                { front: "Ticket?", back: "Vé - Ví dụ: Buy a ticket." },
                { front: "Map?", back: "Bản đồ - Ví dụ: Use a map." },
                { front: "Suitcase?", back: "Vali - Ví dụ: Pack the suitcase." },
                { front: "Passport?", back: "Hộ chiếu - Ví dụ: Show your passport." },
                { front: "Airport?", back: "Sân bay - Ví dụ: Go to the airport." },
                { front: "Beach?", back: "Bãi biển - Ví dụ: Relax on the beach." },
                { front: "Mountain?", back: "Núi - Ví dụ: Climb the mountain." },
                { front: "Tourist?", back: "Du khách - Ví dụ: I am a tourist." },
                { front: "Guide?", back: "Hướng dẫn viên - Ví dụ: Follow the guide." }
            ],
            'sức khỏe và cơ thể': [
                { front: "Head?", back: "Đầu - Ví dụ: My head hurts." },
                { front: "Eye?", back: "Mắt - Ví dụ: Open your eyes." },
                { front: "Ear?", back: "Tai - Ví dụ: Listen with your ears." },
                { front: "Nose?", back: "Mũi - Ví dụ: Smell with your nose." },
                { front: "Mouth?", back: "Miệng - Ví dụ: Eat with your mouth." },
                { front: "Hand?", back: "Tay - Ví dụ: Wash your hands." },
                { front: "Leg?", back: "Chân - Ví dụ: Run with your legs." },
                { front: "Doctor?", back: "Bác sĩ - Ví dụ: See a doctor." },
                { front: "Hospital?", back: "Bệnh viện - Ví dụ: Go to the hospital." },
                { front: "Medicine?", back: "Thuốc - Ví dụ: Take medicine." },
                { front: "Exercise?", back: "Tập thể dục - Ví dụ: Do exercise daily." },
                { front: "Sleep?", back: "Ngủ - Ví dụ: Get enough sleep." },
                { front: "Diet?", back: "Chế độ ăn - Ví dụ: Follow a healthy diet." },
                { front: "Pain?", back: "Đau - Ví dụ: I have pain." },
                { front: "Fever?", back: "Sốt - Ví dụ: I have a fever." }
            ],
            'thời tiết và mùa': [
                { front: "Sun?", back: "Mặt trời - Ví dụ: The sun is shining." },
                { front: "Rain?", back: "Mưa - Ví dụ: It's raining outside." },
                { front: "Cloud?", back: "Mây - Ví dụ: The sky is cloudy." },
                { front: "Wind?", back: "Gió - Ví dụ: The wind is blowing." },
                { front: "Snow?", back: "Tuyết - Ví dụ: It's snowing in winter." },
                { front: "Hot?", back: "Nóng - Ví dụ: The weather is hot." },
                { front: "Cold?", back: "Lạnh - Ví dụ: It's cold today." },
                { front: "Spring?", back: "Mùa xuân - Ví dụ: Flowers bloom in spring." },
                { front: "Summer?", back: "Mùa hè - Ví dụ: Summer is warm." },
                { front: "Autumn?", back: "Mùa thu - Ví dụ: Leaves fall in autumn." },
                { front: "Winter?", back: "Mùa đông - Ví dụ: Winter is cold." },
                { front: "Temperature?", back: "Nhiệt độ - Ví dụ: Check the temperature." },
                { front: "Storm?", back: "Bão - Ví dụ: There's a storm coming." },
                { front: "Fog?", back: "Sương mù - Ví dụ: Drive carefully in fog." },
                { front: "Rainbow?", back: "Cầu vồng - Ví dụ: See the rainbow after rain." }
            ],
            'mua sắm và tiền bạc': [
                { front: "Buy?", back: "Mua - Ví dụ: I buy groceries." },
                { front: "Sell?", back: "Bán - Ví dụ: They sell clothes." },
                { front: "Shop?", back: "Cửa hàng - Ví dụ: Go to the shop." },
                { front: "Market?", back: "Chợ - Ví dụ: Visit the market." },
                { front: "Price?", back: "Giá - Ví dụ: What's the price?" },
                { front: "Discount?", back: "Giảm giá - Ví dụ: Get a discount." },
                { front: "Bill?", back: "Hóa đơn - Ví dụ: Pay the bill." },
                { front: "Coin?", back: "Đồng xu - Ví dụ: Collect coins." },
                { front: "Bank?", back: "Ngân hàng - Ví dụ: Go to the bank." },
                { front: "Credit card?", back: "Thẻ tín dụng - Ví dụ: Use a credit card." },
                { front: "Wallet?", back: "Ví tiền - Ví dụ: Keep money in wallet." },
                { front: "Sale?", back: "Khuyến mãi - Ví dụ: Big sale today." },
                { front: "Customer?", back: "Khách hàng - Ví dụ: Serve the customer." },
                { front: "Receipt?", back: "Hóa đơn nhận - Ví dụ: Keep the receipt." },
                { front: "Exchange?", back: "Trao đổi - Ví dụ: Exchange money." }
            ],
            'sở thích và giải trí': [
                { front: "Read?", back: "Đọc - Ví dụ: I read books." },
                { front: "Watch?", back: "Xem - Ví dụ: Watch movies." },
                { front: "Listen?", back: "Nghe - Ví dụ: Listen to music." },
                { front: "Play?", back: "Chơi - Ví dụ: Play games." },
                { front: "Dance?", back: "Nhảy - Ví dụ: I like to dance." },
                { front: "Sing?", back: "Hát - Ví dụ: Sing a song." },
                { front: "Draw?", back: "Vẽ - Ví dụ: Draw a picture." },
                { front: "Swim?", back: "Bơi - Ví dụ: Swim in the pool." },
                { front: "Run?", back: "Chạy - Ví dụ: Run in the park." },
                { front: "Game?", back: "Trò chơi - Ví dụ: Play video games." },
                { front: "Concert?", back: "Buổi hòa nhạc - Ví dụ: Go to a concert." },
                { front: "Festival?", back: "Lễ hội - Ví dụ: Enjoy the festival." },
                { front: "Book?", back: "Sách - Ví dụ: Read a good book." },
                { front: "Movie?", back: "Phim - Ví dụ: Watch an action movie." },
                { front: "Music?", back: "Âm nhạc - Ví dụ: Listen to pop music." }
            ],
            'công việc và giáo dục': [
                { front: "Job?", back: "Công việc - Ví dụ: Find a job." },
                { front: "Office?", back: "Văn phòng - Ví dụ: Work in an office." },
                { front: "Boss?", back: "Sếp - Ví dụ: Talk to the boss." },
                { front: "Colleague?", back: "Đồng nghiệp - Ví dụ: Meet colleagues." },
                { front: "Salary?", back: "Lương - Ví dụ: Get salary." },
                { front: "Student?", back: "Học sinh - Ví dụ: I am a student." },
                { front: "Teacher?", back: "Giáo viên - Ví dụ: The teacher teaches." },
                { front: "Class?", back: "Lớp học - Ví dụ: Attend class." },
                { front: "Homework?", back: "Bài tập về nhà - Ví dụ: Do homework." },
                { front: "Exam?", back: "Kỳ thi - Ví dụ: Prepare for exam." },
                { front: "University?", back: "Đại học - Ví dụ: Study at university." },
                { front: "Degree?", back: "Bằng cấp - Ví dụ: Get a degree." },
                { front: "Lesson?", back: "Bài học - Ví dụ: Learn a lesson." },
                { front: "Book?", back: "Sách giáo khoa - Ví dụ: Read the textbook." },
                { front: "Pen?", back: "Bút - Ví dụ: Write with a pen." }
            ],
            'động vật và thiên nhiên': [
                { front: "Dog?", back: "Chó - Ví dụ: The dog barks." },
                { front: "Cat?", back: "Mèo - Ví dụ: The cat meows." },
                { front: "Bird?", back: "Chim - Ví dụ: Birds fly." },
                { front: "Fish?", back: "Cá - Ví dụ: Fish swim." },
                { front: "Tree?", back: "Cây - Ví dụ: Plant a tree." },
                { front: "Flower?", back: "Hoa - Ví dụ: Smell the flower." },
                { front: "River?", back: "Sông - Ví dụ: Cross the river." },
                { front: "Mountain?", back: "Núi - Ví dụ: Climb the mountain." },
                { front: "Forest?", back: "Rừng - Ví dụ: Walk in the forest." },
                { front: "Ocean?", back: "Đại dương - Ví dụ: Swim in the ocean." },
                { front: "Animal?", back: "Động vật - Ví dụ: Protect animals." },
                { front: "Plant?", back: "Thực vật - Ví dụ: Water the plants." },
                { front: "Sky?", back: "Bầu trời - Ví dụ: Look at the sky." },
                { front: "Earth?", back: "Trái đất - Ví dụ: Save the Earth." },
                { front: "Sun?", back: "Mặt trời - Ví dụ: The sun shines." }
            ]
        };

        document.addEventListener('DOMContentLoaded', function() {
            const tabButtons = document.querySelectorAll('.tab-button');
            tabButtons.forEach(button => {
                button.addEventListener('click', function() {
                    const tabName = this.getAttribute('data-tab');
                    switchTab(tabName);
                });
            });
            
            document.getElementById('btnGui').addEventListener('click', sendMessage);
            document.getElementById('nhapTin').addEventListener('keypress', function(e) {
                if (e.key === 'Enter') sendMessage();
            });
            
            document.getElementById('btnTaoFlashcard').addEventListener('click', createFlashcards);
        });

        function switchTab(tabName) {
            document.querySelectorAll('.tab-button').forEach(btn => {
                btn.classList.remove('active');
            });
            document.querySelectorAll('.tab-content').forEach(tab => {
                tab.classList.remove('active');
            });
            
            document.querySelector(`[data-tab="${tabName}"]`).classList.add('active');
            document.getElementById(tabName).classList.add('active');
        }

        function sendMessage() {
            const input = document.getElementById('nhapTin');
            const messages = document.getElementById('messages');
            const question = input.value.trim();
            
            if (!question) return;

            const userMessage = document.createElement('div');
            userMessage.className = 'user-message';
            userMessage.innerHTML = `<strong>👤 Bạn:</strong> ${question}`;
            messages.appendChild(userMessage);
            
            input.value = '';
            messages.scrollTop = messages.scrollHeight;

            const loading = document.createElement('div');
            loading.className = 'loading';
            loading.innerHTML = '<strong>🤖 AI:</strong> Đang phân tích...';
            messages.appendChild(loading);
            messages.scrollTop = messages.scrollHeight;

            setTimeout(() => {
                messages.removeChild(loading);
                processQuestion(question, messages);
            }, 800);
        }

        function processQuestion(question, messages) {
            const lowerQuestion = question.toLowerCase();
            let response = ENGLISH_DATABASE.default;
            
            const topics = {
                'thì hiện tại đơn': ['hiện tại đơn', 'present simple'],
                'thì hiện tại tiếp diễn': ['hiện tại tiếp diễn', 'present continuous'],
                '12 thì': ['12 thì', 'tenses', 'các thì'],
                'câu điều kiện': ['câu điều kiện', 'conditional'],
                'câu bị động': ['câu bị động', 'passive voice'],
                'câu tường thuật': ['câu tường thuật', 'reported speech'],
                'động từ khuyết thiếu': ['động từ khuyết thiếu', 'modal verbs'],
                'mệnh đề quan hệ': ['mệnh đề quan hệ', 'relative clauses']
            };

            for (const [topic, keywords] of Object.entries(topics)) {
                if (keywords.some(keyword => lowerQuestion.includes(keyword))) {
                    response = ENGLISH_DATABASE[topic] || ENGLISH_DATABASE.default;
                    break;
                }
            }

            // Xử lý câu hỏi yes/no đơn giản
            if (response === ENGLISH_DATABASE.default) {
                if (lowerQuestion.includes('bầu trời có màu xanh không') || lowerQuestion.includes('is the sky blue')) {
                    response = { title: 'Câu hỏi Yes/No', content: 'Yes, the sky is blue.' };
                } else if (lowerQuestion.includes('tiếng anh có khó không') || lowerQuestion.includes('is english hard')) {
                    response = { title: 'Câu hỏi Yes/No', content: 'Yes, but practice makes perfect!' };
                } else if (lowerQuestion.includes('bạn có phải ai không') || lowerQuestion.includes('are you ai')) {
                    response = { title: 'Câu hỏi Yes/No', content: 'Yes, I am an AI assistant.' };
                }
                // Thêm các câu hỏi yes/no khác nếu cần
            }

            const aiMessage = document.createElement('div');
            aiMessage.className = 'ai-message';
            aiMessage.innerHTML = `<strong>🤖 AI English Master:</strong><br><h3>${response.title}</h3>${response.content}`;
            messages.appendChild(aiMessage);
            messages.scrollTop = messages.scrollHeight;
        }

        function askQuestion(question) {
            document.getElementById('nhapTin').value = question;
            sendMessage();
            switchTab('chat');
        }

        function createFlashcards() {
            const input = document.getElementById('nhapChuDe');
            const container = document.getElementById('flashcards');
            const topic = input.value.trim().toLowerCase();
            
            if (!topic) {
                container.innerHTML = '<div class="loading">Vui lòng nhập chủ đề!</div>';
                return;
            }

            container.innerHTML = '<div class="loading">Đang tạo flashcard...</div>';

            setTimeout(() => {
                let flashcards = FLASHCARD_DATA[topic] || FLASHCARD_DATA['12 thì'];
                
                let html = `<h3>📚 Flashcard: ${topic.toUpperCase()}</h3><div class="flashcard-container">`;
                
                flashcards.forEach((card, index) => {
                    html += `
                        <div class="flashcard">
                            <div class="flashcard-inner">
                                <div class="flashcard-front">
                                    <p>${card.front}</p>
                                </div>
                                <div class="flashcard-back">
                                    <p>${card.back}</p>
                                </div>
                            </div>
                        </div>
                    `;
                });
                
                html += '</div>';
                container.innerHTML = html;
                
                document.querySelectorAll('.flashcard-inner').forEach(card => {
                    card.addEventListener('click', function() {
                        this.classList.toggle('flipped');
                    });
                });
            }, 800);
        }

        switchTab('chat');
    </script>
</body>
</html>
