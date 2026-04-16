<!DOCTYPE html>
<html lang="zh-CN">

<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>春雨心理预约系统</title>
    <style>
        :root {
            --main: #2d5a27;
            --bg: #f5f7f2;
            --white: #ffffff;
            --red: #e53935;
            --text-grey: #666;
        }

        * {
            box-sizing: border-box;
            margin: 0;
            padding: 0;
            font-family: "PingFang SC", "Microsoft YaHei", sans-serif;
        }

        body,
        html {
            width: 100%;
            height: 100%;
            background: var(--bg);
            overflow: hidden;
        }

        /* 页面切换逻辑 */
        .page {
            position: absolute;
            inset: 0;
            display: none;
            flex-direction: column;
            background: var(--bg);
            z-index: 1;
        }

        .active {
            display: flex !important;
            z-index: 100 !important;
        }

        .center-box {
            justify-content: center;
            align-items: center;
            text-align: center;
        }

        /* 通用弹窗样式 */
        .modal-overlay {
            position: fixed;
            inset: 0;
            background: rgba(0, 0, 0, 0.6);
            backdrop-filter: blur(10px);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 3000;
            animation: fadeIn 0.3s;
        }

        .modal-content,
        .modal-box {
            background: #fff;
            width: 85%;
            max-width: 500px;
            padding: 40px;
            border-radius: 40px;
            text-align: center;
            box-shadow: 0 30px 70px rgba(0, 0, 0, 0.2);
            animation: slideUp 0.4s ease-out;
        }

        @keyframes fadeIn {
            from {
                opacity: 0;
            }

            to {
                opacity: 1;
            }
        }

        @keyframes slideUp {
            from {
                transform: translateY(50px);
                opacity: 0;
            }

            to {
                transform: translateY(0);
                opacity: 1;
            }
        }

        /* 欢迎页 */
        .mid-title {
            font-size: 5rem;
            color: var(--main);
            font-weight: 800;
            letter-spacing: 10px;
            margin-bottom: 20px;
            cursor: pointer;
            user-select: none;
        }

        .mid-sub {
            font-size: 2rem;
            color: #888;
            margin-bottom: 80px;
            letter-spacing: 4px;
        }

        /* 表单组件 */
        .form-box {
            width: 70%;
            max-width: 650px;
            background: var(--white);
            padding: 60px 50px;
            border-radius: 40px;
            box-shadow: 0 30px 60px rgba(0, 0, 0, 0.08);
        }

        .m-input {
            width: 100%;
            height: 75px;
            background: #f8faf7;
            border: 2px solid #eee;
            border-radius: 20px;
            padding: 0 30px;
            margin-bottom: 30px;
            font-size: 1.6rem;
            outline: none;
            transition: 0.3s;
        }

        .m-input:focus {
            border-color: var(--main);
            background: #fff;
        }

        .btn-main {
            width: 100%;
            height: 85px;
            background: var(--main);
            color: #fff;
            border: none;
            border-radius: 25px;
            font-size: 2rem;
            font-weight: 600;
            cursor: pointer;
            box-shadow: 0 15px 30px rgba(45, 90, 39, 0.2);
            transition: 0.2s;
        }

        .btn-main:active {
            transform: scale(0.98);
        }

        /* 列表页 */
        .cate-header {
            background: rgba(255, 255, 255, 0.9);
            backdrop-filter: blur(10px);
            padding: 12px 30px;
            position: sticky;
            top: 0;
            z-index: 100;
            width: fit-content;
            margin: 20px auto;
            border-radius: 60px;
            display: flex;
            justify-content: center;
            gap: 10px;
            box-shadow: 0 5px 20px rgba(0, 0, 0, 0.05);
        }

        .tab-pill {
            padding: 10px 30px;
            font-size: 1.4rem;
            font-weight: 600;
            color: #666;
            border-radius: 40px;
            cursor: pointer;
            transition: 0.3s;
        }

        .tab-pill.active {
            background: var(--main);
            color: #fff;
            box-shadow: 0 5px 15px rgba(45, 90, 39, 0.2);
        }

        .list-container {
            width: 90%;
            max-width: 900px;
            margin: 0 auto;
            padding-bottom: 50px;
            overflow-y: auto;
        }

        .doc-card-row {
            display: flex;
            align-items: flex-start;
            background: #fff;
            border-radius: 30px;
            padding: 30px;
            margin-bottom: 25px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.04);
            transition: transform 0.2s;
            cursor: pointer;
            border: 1px solid rgba(0, 0, 0, 0.02);
        }

        .doc-card-row:active {
            transform: scale(0.99);
            background: #fafafa;
        }

        .doc-avatar-circle {
            width: 130px;
            height: 130px;
            border-radius: 50%;
            object-fit: cover;
            flex-shrink: 0;
            margin-right: 30px;
            border: 4px solid #f2f5f0;
        }

        .doc-info-col {
            flex: 1;
            display: flex;
            flex-direction: column;
            justify-content: center;
        }

        .doc-name-row {
            display: flex;
            align-items: baseline;
            margin-bottom: 8px;
        }

        .doc-name-txt {
            font-size: 2.2rem;
            font-weight: 800;
            color: #333;
            margin-right: 15px;
        }

        .doc-title-txt {
            font-size: 1.3rem;
            color: var(--main);
            background: #eef3ec;
            padding: 4px 12px;
            border-radius: 8px;
            font-weight: 600;
        }

        .doc-exp-txt {
            font-size: 1.3rem;
            color: #888;
            margin-bottom: 12px;
        }

        .doc-expert-txt {
            font-size: 1.4rem;
            color: #555;
            line-height: 1.6;
            display: -webkit-box;
            -webkit-line-clamp: 2;
            -webkit-box-orient: vertical;
            overflow: hidden;
            text-overflow: ellipsis;
        }

        /* === 详情页布局修正 === */
        .mini-nav {
            height: 70px;
            background: #fff;
            border-bottom: 1px solid #eee;
            display: flex;
            align-items: center;
            padding: 0 30px;
            flex-shrink: 0;
        }

        .scroll-area {
            flex: 1;
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
            background: #fff;
        }

        /* 名片区 */
        .card-image-box {
            width: 100%;
            background: #f0f0f0;
        }

        #detail-img {
            width: 100%;
            height: auto;
            display: block;
        }

        .info-text-box {
            padding: 30px;
            border-bottom: 10px solid #f5f7f2;
        }

        .data-row {
            margin-bottom: 15px;
            background: #f9f9f9;
            padding: 15px;
            border-radius: 12px;
        }

        .label {
            font-weight: bold;
            color: var(--main);
            display: block;
            margin-bottom: 5px;
        }

        #d-name {
            font-size: 2.8rem;
            font-weight: 800;
            color: #333;
            margin-bottom: 10px;
        }

        #d-title {
            font-size: 1.4rem;
            color: var(--main);
            background: #eef3ec;
            display: inline-block;
            padding: 5px 15px;
            border-radius: 10px;
            font-weight: 600;
            margin-bottom: 20px;
        }

        /* 恢复的预约区域样式 */
        .booking-section {
            background: white;
            padding: 40px 30px;
            text-align: center;
            border-bottom: 10px solid #f5f7f2;
        }

        /* 评价区域样式 */
        .reviews-section {
            padding: 30px 30px 100px 30px;
            background: #fff;
        }

        /* === 侧边栏与悬浮按钮 === */
        .history-trigger {
            position: fixed;
            top: 30px;
            right: 30px;
            z-index: 1000;
            background: white;
            padding: 10px 20px;
            border-radius: 50px;
            border: 3px solid var(--main);
            color: var(--main);
            font-weight: 700;
            font-size: 1.4rem;
            cursor: pointer;
            display: none !important;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        /* 新增：反馈记录按钮，位于预约记录下方 */
        .feedback-trigger {
            position: fixed;
            top: 90px;
            right: 30px;
            z-index: 1000;
            background: #ff9800;
            padding: 10px 20px;
            border-radius: 50px;
            border: 3px solid #f57c00;
            color: white;
            font-weight: 700;
            font-size: 1.4rem;
            cursor: pointer;
            display: none !important;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.1);
        }

        body.admin-active .history-trigger {
            display: block !important;
        }

        body.admin-active .feedback-trigger {
            display: block !important;
        }

        /* 侧边面板通用样式 */
        .side-panel {
            position: fixed;
            right: -650px;
            top: 0;
            width: 600px;
            height: 100%;
            background: #fff;
            z-index: 2000;
            transition: 0.4s;
            box-shadow: -20px 0 50px rgba(0, 0, 0, 0.15);
            display: flex;
            flex-direction: column;
        }

        .side-panel.show {
            right: 0;
        }

        .h-card {
            background: #fff;
            margin: 20px;
            padding: 25px;
            border-radius: 20px;
            border-left: 8px solid var(--main);
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            position: relative;
            border: 1px solid #eee;
        }

        .f-card {
            background: #fff;
            margin: 20px;
            padding: 25px;
            border-radius: 20px;
            border-left: 8px solid #ff9800;
            box-shadow: 0 5px 15px rgba(0, 0, 0, 0.05);
            position: relative;
            border: 1px solid #eee;
        }

        .del-btn {
            position: absolute;
            top: 25px;
            right: 25px;
            color: var(--red);
            border: none;
            background: none;
            font-size: 1.3rem;
            font-weight: 700;
            cursor: pointer;
            text-decoration: underline;
        }

        .star-active {
            color: #ffca28 !important;
        }
    </style>
</head>

<body>
    <div id="float-history" class="history-trigger" onclick="toggleHistory(true)">📅 预约记录</div>
    <div id="float-feedback" class="feedback-trigger" onclick="toggleFeedback(true)">📝 反馈记录</div>

    <div id="p-welcome" class="page active">
        <div
            style="width: 100%; padding: 20px; display:flex; justify-content:space-between; align-items:center; position:absolute; top:0;">
            <div onclick="openFeedbackMenu()"
                style="background:rgba(45,90,39,0.1); color:var(--main); padding:8px 15px; border-radius:20px; font-size:1rem; font-weight:bold; cursor:pointer;">
                💬 服务反馈
            </div>
            <h1 style="font-size: 1.2rem; color: #ddd; font-weight: 800;">春雨心理</h1>
        </div>
        <div class="center-box" style="flex:1; display:flex; flex-direction:column;">
            <h1 class="mid-title" onclick="handleSecretTrigger()">春雨心理</h1>
            <p class="mid-sub">春风化雨 · 润心田</p>
            <button class="btn-main" style="width:300px; border-radius:100px;" onclick="startNewBook()">立即预约</button>
        </div>
    </div>
    <div id="p-reg" class="page center-box">
        <div class="form-box">
            <h2 style="font-size:2.5rem; color:var(--main); margin-bottom:40px; font-weight:700;">完善资料</h2>
            <input type="text" id="u-name" class="m-input" placeholder="您的姓名" oninput="checkName(this)"
                onpaste="checkName(this)">
            <select id="u-sex" class="m-input">
                <option value="">请选择性别</option>
                <option value="男">男</option>
                <option value="女">女</option>
            </select>
            <input type="number" id="u-age" class="m-input" placeholder="您的年龄">
            <input type="tel" id="u-phone" class="m-input" placeholder="联系电话" maxlength="11" oninput="checkPhone(this)"
                onpaste="checkPhone(this)">
            <button class="btn-main" onclick="confirmReg()">确认并进入</button>
        </div>
    </div>
    <div id="p-list" class="page">
        <div class="cate-header">
            <div class="tab-pill active" onclick="filterByCate('全部', this)">全部</div>
            <div class="tab-pill" onclick="filterByCate('少儿心理', this)">少儿心理</div>
            <div class="tab-pill" onclick="filterByCate('婚恋情感', this)">婚恋情感</div>
            <div class="tab-pill" onclick="filterByCate('情绪睡眠', this)">情绪睡眠</div>
        </div>
        <div id="list-box" class="list-container"></div>
    </div>
    <div id="p-detail" class="page">
        <div class="mini-nav">
            <span onclick="showPage('p-list')"
                style="font-weight:bold; color:var(--main); font-size:1.6rem; cursor:pointer;">← 返回列表</span>
        </div>

        <div class="scroll-area" id="detail-scroller">
            <div class="card-image-box">
                <img id="detail-img" src="" onerror="this.src='https://via.placeholder.com/600x400?text=Doctor+Card'">
                <hr style="color: #999; font-size: 1px;">
            </div>

            <div class="info-text-box">
                <h1 id="d-name">医生姓名</h1>
                <div id="d-title">职衔</div>

                <div class="data-row">
                    <span class="label">从业经验：</span>
                    <span id="d-exp"></span>
                </div>
                <div class="data-row">
                    <span class="label">擅长领域：</span>
                    <div id="d-desc"></div>
                </div>
            </div>
            <div class="booking-section">
                <h3 style="font-size:2.2rem; margin-bottom:30px; color:#333; font-weight:700;">预约时间</h3>
                <input type="datetime-local" id="book-time" class="m-input"
                    style="max-width:500px; margin:0 auto 30px auto; display:block;">
                <button class="btn-main" style="max-width:500px; margin:0 auto;" onclick="doBook()">提交申请</button>
            </div>
            <div id="dynamic-reviews" class="reviews-section"></div>
        </div>
    </div>
    <div id="history-panel" class="side-panel">
        <div
            style="padding:40px; border-bottom:1px solid #eee; display:flex; justify-content:space-between; align-items:center;">
            <div>
                <h2 style="font-size:2.5rem; color:var(--main);">预约清单</h2>
                <span onclick="exitAdminMode()"
                    style="color:var(--red); cursor:pointer; font-size:1.2rem; text-decoration:underline;">退出管理模式</span>
            </div>
            <button onclick="toggleHistory(false)"
                style="border:none; background:none; font-size:50px; color:#ccc; line-height:1;">&times;</button>
        </div>
        <div id="history-list" style="flex:1; overflow-y:auto; padding-bottom:50px;"></div>
        <div style="padding:20px; border-top:1px solid #eee; text-align:center;">
            <button onclick="exportHistory()" class="btn-main" style="height:60px; font-size:1.4rem;">📥 导出预约数据</button>
        </div>
    </div>
    <div id="feedback-panel" class="side-panel">
        <div
            style="padding:40px; border-bottom:1px solid #eee; display:flex; justify-content:space-between; align-items:center;">
            <div>
                <h2 style="font-size:2.5rem; color:#ff9800;">反馈与评价</h2>
                <div style="font-size:1.2rem; color:#999; margin-top:5px;">包含普通建议与服务评分</div>
            </div>
            <button onclick="toggleFeedback(false)"
                style="border:none; background:none; font-size:50px; color:#ccc; line-height:1;">&times;</button>
        </div>

        <div style="flex:1; overflow-y:auto; padding-bottom:50px;">
            <h3 style="padding:20px 20px 0; color:#333;">📢 意见建议</h3>
            <div id="feedback-list-advise"></div>

            <h3 style="padding:20px 20px 0; color:#333; border-top:10px solid #f5f5f5;">⭐ 服务评分</h3>
            <div id="feedback-list-star"></div>
        </div>

        <div style="padding:20px; border-top:1px solid #eee; text-align:center;">
            <button onclick="exportFeedback()" class="btn-main"
                style="height:60px; font-size:1.4rem; background:#ff9800;">📥 导出反馈数据</button>
        </div>
    </div>
    <div id="admin-modal" class="modal-overlay">
        <div class="modal-content">
            <h3 id="modal-title" style="color:var(--main); margin-bottom:15px; font-size:2rem;">意见反馈</h3>
            <p id="modal-tips" style="color:#888; margin-bottom:20px; font-size:1.4rem;">请输入您的建议：</p>
            <textarea id="admin-input" class="m-input" style="height:120px; padding-top:15px;"
                placeholder="在此输入..."></textarea>
            <div style="display:flex; gap:15px;">
                <button onclick="closeAdminModal()"
                    style="flex:1; height:60px; border:none; background:#eee; border-radius:15px; font-size:1.6rem;">取消</button>
                <button onclick="checkAdminCode()"
                    style="flex:1; height:60px; border:none; background:var(--main); color:white; border-radius:15px; font-size:1.6rem;">提交</button>
            </div>
        </div>
    </div>
    <div id="success-modal"
        style="position: fixed; inset: 0; background: rgba(0,0,0,0.6); backdrop-filter: blur(10px); display: none; justify-content: center; align-items: center; z-index: 3000;">
        <div
            style="background: #fff; width: 85%; max-width: 500px; padding: 40px; border-radius: 40px; text-align: center; box-shadow: 0 30px 70px rgba(0,0,0,0.2);">
            <div style="font-size:60px; color:#4caf50; margin-bottom:20px;">✓</div>
            <h3 style="font-size:2.4rem; color:#333; margin-bottom:10px;">预约提交成功</h3>
            <p style="font-size:1.6rem; color:#888; margin-bottom:30px;">我们将尽快为您安排工作人员对接</p>
            <button onclick="closeSuccessModal()" class="btn-main"
                style="height:70px; border-radius:50px; width:100%; border:none; background:var(--main); color:white; font-size:1.8rem;">好的</button>
        </div>
    </div>
    <div id="menu-modal" class="modal-overlay" onclick="closeAllModals()">
        <div class="modal-box" onclick="event.stopPropagation()">
            <h2 style="font-size:1.8rem; margin-bottom:20px; color:var(--main);">请选择反馈类型</h2>
            <div style="display:flex; flex-direction:column; gap:15px;">
                <button onclick="openGeneralFeedback()"
                    style="padding:15px; border:none; background:var(--main); color:#fff; border-radius:12px; font-size:1.2rem;">📝
                    意见反馈 / 管理入口</button>
                <button onclick="openEvalSelect()"
                    style="padding:15px; border:none; background:#ff9800; color:#fff; border-radius:12px; font-size:1.2rem;">⭐
                    服务评价 (给老师打分)</button>
            </div>
        </div>
    </div>

    <div id="eval-select-modal" class="modal-overlay" onclick="closeAllModals()">
        <div class="modal-box" onclick="event.stopPropagation()">
            <h2 style="font-size:1.6rem; margin-bottom:15px; color:#333;">请选择要评价的老师</h2>
            <div id="eval-doc-list"
                style="display:flex; flex-wrap:wrap; gap:10px; justify-content:center; max-height:300px; overflow-y:auto;">
            </div>
        </div>
    </div>
    <div id="eval-input-modal" class="modal-overlay" onclick="closeAllModals()">
        <div class="modal-box" onclick="event.stopPropagation()">
            <h2 id="eval-target-name" style="font-size:1.6rem; color:var(--main);">评价</h2>
            <div id="star-container" style="font-size:2.5rem; color:#ddd; margin:15px 0; letter-spacing:5px;">
                <span onclick="rateStar(1)">★</span><span onclick="rateStar(2)">★</span><span
                    onclick="rateStar(3)">★</span><span onclick="rateStar(4)">★</span><span
                    onclick="rateStar(5)">★</span>
            </div>
            <textarea id="eval-text" placeholder="这位老师给您的感觉如何？(选填)"
                style="width: 100%; height: 80px; padding: 10px; border: 1px solid #ddd; border-radius: 10px; margin-bottom:15px;"></textarea>
            <button onclick="submitEvaluation()"
                style="width:100%; padding:12px; background:var(--main); color:white; border:none; border-radius:10px; font-size:1.2rem;">提交评价</button>
        </div>
    </div>
    <script>
        const PUSH_PLUS_TOKEN = 'bb193a7a3b3c461ebe974c94ae13235a';
        const doctors = [
            { id: 1, name: "蔡宝鸿", cate: "情绪睡眠", title: ["国家二级咨询师", "A级沙盘培训师"], exp: "20余年从业经验", expert: "擅长沙盘游戏、梦境分析，解决成人情绪困扰及中年危机。", time: "需提前预约" },
            { id: 2, name: "范春玲", cate: "情绪睡眠", title: ["精神科副主任医师", "心理治疗师"], exp: "40余年临床经验", expert: "专注失眠焦虑及身心疾病，提供医学与心理结合的调理。", time: "需提前预约" },
            { id: 3, name: "陶桃", cate: "情绪睡眠", title: ["注册催眠治疗师", "三级心理咨询师"], exp: "15年从业 / 7000+小时", expert: "精通催眠，高效解决中高考压力、失眠及沟通障碍。", time: "需提前预约" },
            { id: 4, name: "盛云霞", cate: "婚恋情感", title: ["国家二级咨询师", "婚姻家庭咨询师"], exp: "个案经验 8000+小时", expert: "专注夫妻矛盾、情感修复及情感引起的焦虑抑郁疏导。", time: "需提前预约" },
            { id: 5, name: "孙波", cate: "少儿心理", title: ["国家二级咨询师", "儿童学习能力专家"], exp: "个案经验 1000+小时", expert: "擅长感统训练、专注力提升，解决厌学及动力不足问题。", time: "需提前预约" },
            { id: 6, name: "乔春琴", cate: "少儿心理", title: ["国家二级咨询师", "系统家庭治疗师"], exp: "多年教育心理实战", expert: "擅长改善亲子沟通、化解逆反心理及职场情绪管理。", time: "需提前预约" },
            { id: 7, name: "刘玉春", cate: "婚恋情感", title: ["教育学博士", "二级心理咨询师"], exp: "18年高校咨询经验", expert: "博士级指导，解决复杂婚姻危机、亲子僵局及学生心理。", time: "周四至周日 (需预约)" },
            { id: 8, name: "禹葵", cate: "少儿心理", title: ["国家二级咨询师", "催眠治疗师"], exp: "12年从业 / 7000+小时", expert: "擅长青少年减压赋能，解决考前焦虑，提升内心自驱力。", time: "需提前预约" },
            { id: 9, name: "李小云", cate: "少儿心理", title: ["三级心理咨询师", "沙盘游戏咨询师"], exp: "个案经验 1000+小时", expert: "借助沙盘解决儿童行为问题，改善亲子紧张关系。", time: "周四可约 (需协商)" },
            { id: 10, name: "苗田", cate: "少儿心理", title: ["三级心理咨询师", "助理社会工作师"], exp: "多年社区服务经验", expert: "擅长青少年日常疏导、家庭和谐指导及老年心理评估。", time: "需提前预约" },
            { id: 11, name: "李凯", cate: "情绪睡眠", title: ["应用心理学博士", "注册心理师"], exp: "个案经验 2500+小时", expert: "擅长抑郁焦虑干预，及儿童青少年成长创伤修复。", time: "需提前预约" },
            { id: 12, name: "姚春焱", cate: "婚恋情感", title: ["家庭治疗师", "生涯规划师"], exp: "个案经验 1500+小时", expert: "解决家庭情感纠纷、职场人际压力及哀伤疗愈。", time: "周一至周日 (提前预约)" },
            { id: 13, name: "林巧", cate: "少儿心理", title: ["三级心理咨询师", "体觉疗法咨询师"], exp: "个案经验 700+小时", expert: "通过身体感知调理焦虑，帮助青少年建立自我认同。", time: "需提前预约" },
            { id: 14, name: "赵瑞荣", cate: "少儿心理", title: ["国家二级咨询师", "就业指导讲师"], exp: "8年从业 / 咨询500余人", expert: "关注学生心态建设，提供就业焦虑疏导及考前压力管理。", time: "需提前预约" },
            { id: 15, name: "张妮", cate: "婚恋情感", title: ["公立三甲治疗师", "三级心理咨询师"], exp: "4年从业 / 1200+小时", expert: "医院实操经验，解决女性情感困惑及人际敏感问题。", time: "需提前预约" },
            { id: 16, name: "刘暖暖", cate: "少儿心理", title: ["心理学博士", "沙盘游戏分析师"], exp: "个案经验 600+小时", expert: "擅长艺术治疗，通过绘画/沙盘化解孩子成长心结。", time: "需提前预约" },
            { id: 17, name: "葫萌萌", cate: "少儿心理", title: ["初级心理治疗师", "医学本科背景"], exp: "医学与心理双重背景", expert: "专注青少年心理健康教育，提供科学严谨的成长指导。", time: "周三、周四较灵活" },
            { id: 18, name: "符德芳", cate: "少儿心理", title: ["三级心理咨询师", "老年能力评估师"], exp: "个案经验 400+小时", expert: "擅长化解青春期叛逆、厌学，及特殊群体心理关怀。", time: "需提前预约" },
            { id: 19, name: "章之乐", cate: "情绪睡眠", title: ["心理学硕士", "资深音乐治疗师"], exp: "个案时长 8000+小时", expert: "通过旋律疏导深层情绪，解决产后抑郁及睡眠障碍。", time: "需提前预约" },
            { id: 20, name: "张曼君", cate: "少儿心理", title: ["团体沙盘引导师", "助理社会工作师"], exp: "7年经验 / 300+个案", expert: "擅长青少年团体活动与心理剧，帮助孩子重拾自信。", time: "需提前预约" },
        ];

        let myHistory = JSON.parse(localStorage.getItem('chunyu_list_v2') || '[]');
        let myReviews = JSON.parse(localStorage.getItem('chunyu_reviews_v2') || '[]');
        let myFeedbacks = JSON.parse(localStorage.getItem('chunyu_advise_v2') || '[]');
        let activeDoc = null;
        let evalTargetId = null;
        let currentRating = 5;
        const ADMIN_CODE = "查询预约记录";

        let secretCount = 0;
        function handleSecretTrigger() {
            secretCount++;
            if (secretCount === 5) {
                openGeneralFeedback();
                secretCount = 0;
            }
        }

        // 姓名校验：禁止标点、符号、数字，只允许中文/英文
        function checkName(input) {
            input.value = input.value.replace(/[^\u4e00-\u9fa5a-zA-Z]/g, '');
        }

        // 电话校验：只允许数字，最多11位
        function checkPhone(input) {
            input.value = input.value.replace(/\D/g, '');
            if (input.value.length > 11) input.value = input.value.slice(0, 11);
        }

        function openFeedbackMenu() { document.getElementById('menu-modal').style.display = 'flex'; }
        function closeAllModals() {
            document.querySelectorAll('.modal-overlay').forEach(el => el.style.display = 'none');
            toggleHistory(false);
            toggleFeedback(false);
        }

        function openGeneralFeedback() {
            closeAllModals();
            document.getElementById('admin-modal').style.display = 'flex';
            document.getElementById('admin-input').value = "";
            document.getElementById('admin-input').placeholder = "请输入您的意见";
        }

        function openEvalSelect() {
            closeAllModals();
            const list = document.getElementById('eval-doc-list');
            list.innerHTML = "";
            doctors.forEach(d => {
                const btn = document.createElement('div');
                btn.style.cssText = "width:45%; background:#f9f9f9; padding:10px; border-radius:10px; cursor:pointer; border:1px solid #eee; display:flex; align-items:center;";
                btn.innerHTML = `-
                <img src="images/t${d.id}_head.jpg" onerror="this.src='https://viaplaceholder.com/40'" style="width:40px; height:40px; border-radius:50%; margin-right:5px;">
                <span style="font-weight:bold; font-size:1.2rem;">${d.name}</span>
            `;
                btn.onclick = () => openEvalInput(d);
                list.appendChild(btn);
            });
            document.getElementById('eval-select-modal').style.display = 'flex';
        }

        function openEvalInput(doc) {
            document.getElementById('eval-select-modal').style.display = 'none';
            evalTargetId = doc.id;
            currentRating = 5;
            document.getElementById('eval-target-name').innerText = `评价：${doc.name}老师`;
            updateStars();
            document.getElementById('eval-input-modal').style.display = 'flex';
        }

        function rateStar(n) { currentRating = n; updateStars(); }
        function updateStars() {
            const stars = document.getElementById('star-container').children;
            for (let i = 0; i < 5; i++) stars[i].className = i < currentRating ? "star-active" : "";
        }

        function submitEvaluation() {
            const txt = document.getElementById('eval-text').value.trim();
            const review = {
                id: Date.now(),
                docId: evalTargetId,
                stars: currentRating,
                content: txt || "用户未填写文字评价",
                time: new Date().toLocaleString()
            };
            myReviews.push(review);
            localStorage.setItem('chunyu_reviews_v2', JSON.stringify(myReviews));
            alert("感谢您的评价！");
            closeAllModals();
            if (activeDoc && activeDoc.id === evalTargetId) showDocDetail(activeDoc);
        }

        function showPage(id) {
            document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
            document.getElementById(id).classList.add('active');
            window.scrollTo(0, 0);
        }

        function startNewBook() {
            document.getElementById('u-name').value = "";
            document.getElementById('u-phone').value = "";
            document.getElementById('book-time').value = "";
            showPage('p-reg');
        }

        function confirmReg() {
            const name = document.getElementById('u-name').value.trim();
            const phone = document.getElementById('u-phone').value.trim();

            // 姓名校验
            const nameReg = /^[\u4e00-\u9fa5a-zA-Z]{2,15}$/;
            if (!nameReg.test(name)) {
                alert("姓名只能是中文或英文，不能有标点、数字、符号！");
                return;
            }

            // 电话11位数字校验
            const phoneReg = /^1\d{10}$/;
            if (!phoneReg.test(phone)) {
                alert("请输入11位有效手机号码！");
                return;
            }

            if (!name || !phone) return alert("请填写姓名和电话");
            renderList('全部');
            showPage('p-list');
        }

        function filterByCate(cate, btn) {
            document.querySelectorAll('.tab-pill').forEach(p => p.classList.remove('active'));
            if (btn) btn.classList.add('active');
            renderList(cate);
        }

        function renderList(targetCate) {
            const box = document.getElementById('list-box');
            if (!box) return;
            box.innerHTML = "";
            const filtered = targetCate === '全部' ? doctors : doctors.filter(d => d.cate === targetCate);
            filtered.forEach(d => {
                const row = document.createElement('div');
                row.className = "doc-card-row";
                row.style.cursor = "pointer";
                row.innerHTML = `
                <img src="images/t{d.id}_head.jpg" class="doc-avatar-circle" onerror="this.src='https://via.placeholder.com/130?text=Doctor'">
                <div class="doc-info-col">
                    <div class="doc-name-row">
                        <span class="doc-name-txt">${d.name}</span>
                        <span class="doc-title-txt">${Array.isArray(d.title) ? d.title[0] : d.title}</span>
                    </div>
                    <div class="doc-exp-txt">📅 ${d.exp}</div>
                    <div class="doc-expert-txt">擅长：${d.expert}</div>
                </div>
            `;
                row.onclick = () => showDocDetail(d);
                box.appendChild(row);
            });
        }

        function showDocDetail(doc) {
            if (!doc) return;
            activeDoc = doc;

            const imgEl = document.getElementById('detail-img');
            if (imgEl) imgEl.src = `images/t${doc.id}_card.jpg`;
            document.getElementById('d-name').innerText = doc.name;
            document.getElementById('d-title').innerText = Array.isArray(doc.title) ? doc.title.join(' | ') : doc.title;
            document.getElementById('d-exp').innerText = doc.exp;
            document.getElementById('d-desc').innerText = doc.expert;

            const docReviews = (myReviews || []).filter(r => r.docId === doc.id);
            let avgScore = docReviews.length > 0 ? (docReviews.reduce((sum, r) => sum + r.stars, 0) / docReviews.length).toFixed(1) : "5.0";

            const reviewHTML = `
            <div style="margin-top:20px; border-top:1px solid #eee; padding-top:20px;">
                <h3 style="font-size:1.4rem; margin-bottom:10px;">评价 (${docReviews.length}) <span style="color:#ffca28;">★ ${avgScore}</span></h3>
                <div id="review-list">
                    ${docReviews.length === 0 ? '<div style="color:#999;text-align:center;">暂无评价</div>' :
                    docReviews.slice().reverse().map(r => `
                        <div style="background:#f9f9f9; padding:10px; border-radius:8px; margin-bottom:10px; font-size:1.1rem;">
                            <div style="color:#ff9800;">${"★".repeat(r.stars)} <span style="color:#999; font-size:0.8rem; margin-left:5px;">${r.time.split(' ')[0]}</span></div>
                            <div style="margin-top:5px; color:#444;">${r.content}</div>
                        </div>
                    `).join('')}
                </div>
            </div>
        `;
            document.getElementById('dynamic-reviews').innerHTML = reviewHTML;

            showPage('p-detail');
            const scroller = document.getElementById('detail-scroller');
            if (scroller) scroller.scrollTop = 0;
        }

        function doBook() {
            const timeInput = document.getElementById('book-time');
            const timeVal = timeInput ? timeInput.value : "";
            if (!timeVal) return alert("请选择预约时间");
            const uName = document.getElementById('u-name').value;
            const uSex = document.getElementById('u-sex').value;
            const uAge = document.getElementById('u-age').value;
            const uPhone = document.getElementById('u-phone').value;

            const docName = activeDoc ? activeDoc.name : "未选择";
            const bookTime = timeVal.replace('T', ' ');
            if (!uName || !uPhone) return alert("您的信息失效，请重新填写");

            myHistory.push({ id: Date.now(), uName, uSex, uAge, uPhone, docName, bookTime });
            localStorage.setItem('chunyu_list_v2', JSON.stringify(myHistory));
            sendWxNotice(uName, uSex, uPhone, docName, bookTime);

            const modal = document.getElementById('success-modal');
            if (modal) modal.style.display = 'flex';
        }

        function sendWxNotice(name, sex, phone, doc, time) {
            if (!PUSH_PLUS_TOKEN || PUSH_PLUS_TOKEN.length < 10) return;
            const content = `<b>收到新预约单</b><br>姓名：${name}<br>性别：${sex}<br>电话：${phone}<br>医生：${doc}<br>预约时间：${time}`;
            fetch('https://www.pushplus.plus/send', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify({ token: PUSH_PLUS_TOKEN, title: `预约提醒：${name}`, content: content, template: 'html' })
            }).catch(err => console.error(err));
        }

        function checkAdminCode() {
            const val = document.getElementById('admin-input').value;
            if (val === ADMIN_CODE) {
                document.body.classList.add('admin-active');
                document.getElementById('modal-title').innerText = "管理后台";
                alert("验证通过，管理按钮已在右上角开启");
                closeAdminModal();
            } else {
                if (val.trim()) {
                    const feedback = {
                        id: Date.now(),
                        content: val.trim(),
                        time: new Date().toLocaleString()
                    };
                    myFeedbacks.push(feedback);
                    localStorage.setItem('chunyu_advise_v2', JSON.stringify(myFeedbacks));
                    alert("感谢您的宝贵建议！");
                }
                closeAdminModal();
            }
        }

        function closeAdminModal() {
            document.getElementById('admin-modal').style.display = 'none';
            document.getElementById('admin-input').value = "";
        }

        function closeSuccessModal() {
            document.getElementById('success-modal').style.display = 'none';
            showPage('p-welcome');
        }

        function exitAdminMode() {
            if (confirm("确定退出管理模式并隐藏记录按钮吗？")) {
                document.body.classList.remove('admin-active');
                toggleHistory(false);
                toggleFeedback(false);
                showPage('p-welcome');
            }
        }

        function toggleHistory(show) {
            const panel = document.getElementById('history-panel');
            if (show) {
                renderHistory();
                panel.classList.add('show');
            } else {
                panel.classList.remove('show');
            }
        }

        function renderHistory() {
            const list = document.getElementById('history-list');
            list.innerHTML = myHistory.length ? "" : "<div style='text-align:center;padding-top:100px;color:#ccc'>暂无记录</div>";
            [...myHistory].reverse().forEach(item => {
                const div = document.createElement('div');
                div.className = "h-card";
                div.innerHTML = `
                <button class="del-btn" onclick="delHistory(${item.id})">删除</button>
                <div style="font-size:1.8rem; font-weight:700; color:var(--main); margin-bottom:10px;">${item.docName}</div>
                <div style="font-size:1.3rem; color:#555; line-height:1.6;">
                    时间：${item.bookTime}<br>
                    客户：${item.uName} (${item.uSex} ${item.uAge}岁)<br>
                    电话：${item.uPhone}
                </div>`;
                list.appendChild(div);
            });
        }

        function delHistory(id) {
            if (confirm("删除此预约记录？")) {
                myHistory = myHistory.filter(h => h.id !== id);
                localStorage.setItem('chunyu_list_v2', JSON.stringify(myHistory));
                renderHistory();
            }
        }

        function exportHistory() {
            if (!myHistory.length) return alert("无预约数据");
            let txt = "===== 预约记录 =====\n\n";
            myHistory.forEach((item, index) => {
                txt += `${index + 1}. 【${item.docName}】\n   时间：${item.bookTime}\n   客户：${item.uName} (${item.uPhone})\n------------------------------\n`;
            });
            downloadTxt(txt, "预约记录");
        }

        function toggleFeedback(show) {
            const panel = document.getElementById('feedback-panel');
            if (show) {
                renderFeedback();
                panel.classList.add('show');
            } else {
                panel.classList.remove('show');
            }
        }

        function renderFeedback() {
            const boxAdvise = document.getElementById('feedback-list-advise');
            boxAdvise.innerHTML = myFeedbacks.length ? "" : "<div style='text-align:center;padding:20px;color:#ccc'>暂无建议</div>";
            [...myFeedbacks].reverse().forEach(item => {
                const div = document.createElement('div');
                div.className = "f-card";
                div.innerHTML = `
                <button class="del-btn" onclick="delFeedback('advise', ${item.id})">删除</button>
                <div style="font-size:1.2rem; color:#333; margin-top:10px;">${item.content}</div>
                <div style="font-size:1rem; color:#999; margin-top:10px;">${item.time}</div>
            `;
                boxAdvise.appendChild(div);
            });
            const boxStar = document.getElementById('feedback-list-star');
            boxStar.innerHTML = myReviews.length ? "" : "<div style='text-align:center;padding:20px;color:#ccc'>暂无评分</div>";
            [...myReviews].reverse().forEach(item => {
                const docName = (doctors.find(d => d.id === item.docId) || {}).name || "未知医生";
                const div = document.createElement('div');
                div.className = "f-card";
                div.style.borderLeftColor = "#4caf50";
                div.innerHTML = `
                <button class="del-btn" onclick="delFeedback('review', ${item.id})">删除</button>
                <div style="font-weight:bold; font-size:1.4rem; color:#333;">${docName} <span style="color:#ffca28;">★${item.stars}</span></div>
                <div style="font-size:1.2rem; color:#555; margin-top:5px;">${item.content}</div>
                <div style="font-size:1rem; color:#999; margin-top:10px;">${item.time}</div>
            `;
                boxStar.appendChild(div);
            });
        }

        function delFeedback(type, id) {
            if (!confirm("确定删除此条记录？")) return;
            if (type === 'advise') {
                myFeedbacks = myFeedbacks.filter(f => f.id !== id);
                localStorage.setItem('chunyu_advise_v2', JSON.stringify(myFeedbacks));
            } else {
                myReviews = myReviews.filter(r => r.id !== id);
                localStorage.setItem('chunyu_reviews_v2', JSON.stringify(myReviews));
            }
            renderFeedback();
        }

        function exportFeedback() {
            let txt = "===== 意见反馈与评价导出 =====\n\n[板块1：意见建议]\n";
            myFeedbacks.forEach((f, i) => {
                txt += `${i + 1}. ${f.content} (${f.time})\n`;
            });
            txt += "\n\n[板块2：服务评分]\n";
            myReviews.forEach((r, i) => {
                const dName = (doctors.find(d => d.id === r.docId) || {}).name || "未知";
                txt += `${i + 1}. 评价${dName}：${r.stars}星 - ${r.content} (${r.time})\n`;
            });
            downloadTxt(txt, "反馈与评价数据");
        }

        function downloadTxt(content, filename) {
            const blob = new Blob([content], { type: 'text/plain' });
            const link = document.createElement('a');
            link.href = URL.createObjectURL(blob);
            link.download = `春雨_${filename}_${new Date().toLocaleDateString()}.txt`;
            link.click();
        }
    </script>
</body>

</html>
