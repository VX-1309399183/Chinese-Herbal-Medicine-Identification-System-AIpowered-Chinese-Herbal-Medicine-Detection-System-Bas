YOLO+deepseek 中草药识别系统 AI加持下基于YOLO算法的中草药检测系统
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/44b3a5da09e24c7884a90d25e610c6c6.png)

架构模式：前后端分离的架构模式
后端语言：JAVA-8、Python-3
开发框架：SpringBoot-2.3.7
前端语言：Vue-3.2.45
智 能 AI：DeepSeek
数 据 库：MySQL
算 法：YOLO
系统角色：管理员、用户
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/eb9af945b23642349e40708c94a5dc42.png)

管理员模块：
首页
图像检测
视频检测
摄像检测
图片识别记录
视频识别记录
摄像识别记录
用户管理
个人中心
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/005021cf0ffe4526b6c46f0e7d267029.png)

用户页面：
首页
图像检测
视频检测
摄像检测
图片识别记录
视频识别记录
摄像识别记录
个人中心
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/71c636121c8e4f95bb3751093a7acaaf.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/7f595ab72bbc4e7cbebd03e788d4b9bf.png)
1
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/b737827316b64a8eaacf647779c2d589.png)


技术栈（SpringBoot + Vue3 + YOLO + DeepSeek），并实现核心的“图像检测”流程。基于此框架进行扩展。

### 1. 项目结构概览

```text
project-root/
├── backend-java/           # SpringBoot 后端 (业务逻辑、用户管理、记录存储)
│   ├── src/main/java/com/yolo/
│   │   ├── controller/     # 控制层 (API 接口)
│   │   ├── service/        # 服务层
│   │   ├── entity/         # 数据库实体
│   │   └── config/         # 配置 (跨域、Swagger等)
│   └── pom.xml
├── backend-python/         # Python 后端 (AI 推理服务)
│   ├── app.py              # Flask/FastAPI 服务
│   ├── yolov8_model.pt     # 训练好的中草药YOLO模型
│   └── requirements.txt
├── frontend-vue/           # Vue3 前端
│   ├── src/
│   │   ├── views/          # 页面 (Home, ImageDetect, VideoDetect...)
│   │   ├── components/     # 组件 (Upload, ResultTable...)
│   │   ├── api/            # Axios 请求封装
│   │   └── router/         # 路由
│   └── package.json
└── database/               # SQL 脚本
    └── schema.sql
```

---

### 2. 数据库设计 (MySQL)

首先定义核心数据表，用于存储检测记录。

```sql
-- database/schema.sql

CREATE DATABASE IF NOT EXISTS yolo_herb_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
USE yolo_herb_db;

-- 用户表
CREATE TABLE users (
    id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL, -- 加密存储
    role ENUM('ADMIN', 'USER') DEFAULT 'USER',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- 检测记录表 (图片/视频通用，通过 type 区分)
CREATE TABLE detection_records (
    id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT,
    file_path VARCHAR(255) NOT NULL, -- 原始文件路径
    result_json TEXT,                -- 存储检测结果 JSON (类别, 置信度, 坐标)
    ai_assistant VARCHAR(50),        -- 使用的AI助手 (DeepSeek/Qwen等，用于后续扩展分析)
    model_version VARCHAR(50),       # 模型版本 (best.onnx)
    confidence_threshold DECIMAL(3,2), # 阈值
    detect_type ENUM('IMAGE', 'VIDEO', 'CAMERA') DEFAULT 'IMAGE',
    total_time_ms INT,               -- 耗时
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(id)
);
```

---

### 3. 后端实现 (Java SpringBoot)

主要负责用户鉴权、文件上传接收、调用Python AI服务、保存记录。

**依赖 (pom.xml 片段):**
需要 `spring-boot-starter-web`, `mybatis-plus`, `lombok`, `hutool` (文件处理)。

**核心控制器 (ImageController.java):**

```java
package com.yolo.controller;

import com.yolo.service.DetectionService;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.multipart.MultipartFile;

import java.util.HashMap;
import java.util.Map;

@RestController
@RequestMapping("/api/detect")
@CrossOrigin(origins = "*") // 开发环境允许跨域
public class ImageController {

    @Autowired
    private DetectionService detectionService;

    // 图像检测接口
    @PostMapping("/image")
    public Map<String, Object> detectImage(
            @RequestParam("file") MultipartFile file,
            @RequestParam(value = "model", defaultValue = "best.onnx") String model,
            @RequestParam(value = "threshold", defaultValue = "0.5") Double threshold,
            @RequestParam(value = "userId", defaultValue = "1") Integer userId // 实际应从Session获取
    ) {
        Map<String, Object> result = new HashMap<>();
        try {
            // 调用服务层处理：保存文件 -> 调Python接口 -> 存数据库
            Map<String, Object> detectResult = detectionService.processImage(file, model, threshold, userId);
            result.put("code", 200);
            result.put("data", detectResult);
            result.put("msg", "检测成功");
        } catch (Exception e) {
            result.put("code", 500);
            result.put("msg", "检测失败: " + e.getMessage());
        }
        return result;
    }
}
```

**核心服务 (DetectionService.java):**

```java
package com.yolo.service;

import org.springframework.stereotype.Service;
import org.springframework.web.multipart.MultipartFile;
import java.io.File;
import java.io.IOException;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.nio.file.Files;
import java.nio.file.Paths;
import java.util.UUID;

@Service
public class DetectionService {

    private static final String PYTHON_AI_URL = "http://localhost:8000/predict"; // Python服务地址

    public Map<String, Object> processImage(MultipartFile file, String model, Double threshold, Integer userId) throws Exception {
        // 1. 保存上传的文件
        String fileName = UUID.randomUUID() + "_" + file.getOriginalFilename();
        String filePath = "uploads/" + fileName;
        File dest = new File(filePath);
        if (!dest.getParentFile().exists()) dest.getParentFile().mkdirs();
        file.transferTo(dest);

        // 2. 调用 Python AI 服务 (发送文件路径或二进制流)
        // 这里简化为发送文件路径，实际生产建议发送流或对象存储URL
        HttpClient client = HttpClient.newHttpClient();
        HttpRequest request = HttpRequest.newBuilder()
                .uri(java.net.URI.create(PYTHON_AI_URL + "?img_path=" + dest.getAbsolutePath() + "&model=" + model + "&conf=" + threshold))
                .GET()
                .build();
        
        HttpResponse<String> response = client.send(request, HttpResponse.BodyHandlers.ofString());
        
        // 假设Python返回JSON字符串: {"boxes": [...], "classes": [...], "time": 0.35}
        String aiResultJson = response.body(); 

        // 3. 保存到 MySQL 数据库 (伪代码)
        // recordMapper.insert(new Record(userId, filePath, aiResultJson, ...));

        // 4. 返回结果给前端
        // 解析 aiResultJson 并组装前端需要的格式 (包含标注后的图片URL等)
        Map<String, Object> finalResult = new java.util.HashMap<>();
        finalResult.put("imageUrl", "/uploads/" + fileName); // 前端展示原图
        finalResult.put("aiData", com.alibaba.fastjson.JSON.parseObject(aiResultJson)); // 前端绘制框
        finalResult.put("time", 0.35); 
        
        return finalResult;
    }
}
```

---

### 4. AI 推理服务 (Python FastAPI)

这是系统的核心，加载YOLO模型并进行推理。

**依赖 (requirements.txt):**
`fastapi`, `uvicorn`, `ultralytics` (YOLOv8/v10), `opencv-python`, `python-multipart`

**代码 (app.py):**

```python
from fastapi import FastAPI, Query
from ultralytics import YOLO
import cv2
import time
import os

app = FastAPI()

# 加载模型 (启动时加载一次)
# 假设你已经训练好了中草药模型，保存为 best.pt 或导出为 best.onnx
model = YOLO("yolov8n-herb.pt") 

@app.get("/predict")
def predict(img_path: str = Query(...), model: str = "best.onnx", conf: float = 0.5):
    start_time = time.time()
    
    # 读取图片
    img = cv2.imread(img_path)
    if img is None:
        return {"error": "Image not found"}

    # 推理
    # 如果使用了 ONNX 加速，可以在加载模型时指定 task='detect'
    results = model.predict(source=img, conf=conf, verbose=False)
    
    end_time = time.time()
    total_time = end_time - start_time

    # 解析结果
    boxes_data = []
    for r in results:
        for box in r.boxes:
            cls_id = int(box.cls[0])
            cls_name = model.names[cls_id]
            conf_score = float(box.conf[0])
            xyxy = box.xyxy[0].tolist() # [x1, y1, x2, y2]
            
            boxes_data.append({
                "class": cls_name,
                "confidence": round(conf_score, 4),
                "box": xyxy
            })

    # 可选：在图上画框并保存，返回新图URL (此处省略画图代码，前端也可根据box自行绘制)
    
    return {
        "detections": boxes_data,
        "inference_time": round(total_time, 4),
        "count": len(boxes_data)
    }

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="0.0.0.0", port=8000)
```

---

### 5. 前端实现 (Vue 3 + Element Plus)

使用 Vue 3 Composition API 和 ECharts (用于首页图表)。

**核心页面：图像检测 (ImageDetect.vue)**

```html
<template>
  <div class="detect-container">
    <!-- 顶部控制栏 -->
    <div class="control-panel">
      <el-select v-model="form.model" placeholder="选择模型">
        <el-option label="best.onnx" value="best.onnx" />
        <el-option label="best.pt" value="best.pt" />
      </el-select>
      
      <el-slider v-model="form.threshold" :min="0.1" :max="1.0" :step="0.05" style="width: 200px; margin: 0 20px;" />
      <span>置信度: {{ form.threshold }}</span>

      <el-button type="primary" @click="handleUpload" :loading="loading">开始检测</el-button>
      <el-button type="success" @click="exportPDF">PDF导出</el-button>
    </div>

    <!-- 结果显示区 -->
    <div class="result-area">
      <div class="image-box">
        <!-- 使用 canvas 或 div 绝对定位来绘制检测框 -->
        <div class="canvas-wrapper" ref="imgWrapper">
          <img :src="currentImageUrl" v-if="currentImageUrl" crossorigin="anonymous" />
          <div 
            v-for="(box, index) in detectionBoxes" 
            :key="index"
            class="detection-box"
            :style="{
              left: box.box[0] + 'px',
              top: box.box[1] + 'px',
              width: (box.box[2] - box.box[0]) + 'px',
              height: (box.box[3] - box.box[1]) + 'px'
            }"
          >
            <span class="label">{{ box.class }} {{ box.confidence }}</span>
          </div>
        </div>
        <el-upload action="#" :http-request="customUpload" :show-file-list="false" v-if="!currentImageUrl">
          <el-button>上传图片</el-button>
        </el-upload>
      </div>

      <!-- 侧边栏详细数据 -->
      <div class="info-panel" v-if="detectionBoxes.length > 0">
        <h3>识别结果</h3>
        <p>总耗时: {{ totalTime }}秒</p>
        <el-table :data="detectionBoxes" border>
          <el-table-column prop="class" label="中草药名称" />
          <el-table-column prop="confidence" label="置信度">
            <template #default="scope">{{ (scope.row.confidence * 100).toFixed(2) }}%</template>
          </el-table-column>
        </el-table>
        
        <!-- 模拟 DeepSeek 分析 -->
        <div class="ai-analysis">
          <h4>AI 助手 (DeepSeek) 分析:</h4>
          <p>检测到 {{ detectionBoxes.length }} 株中草药，主要品种为 {{ mainHerb }}，生长状态良好...</p>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive } from 'vue';
import axios from 'axios';

const form = reactive({ model: 'best.onnx', threshold: 0.5 });
const currentImageUrl = ref('');
const detectionBoxes = ref([]);
const totalTime = ref(0);
const loading = ref(false);

// 自定义上传逻辑
const customUpload = async (options) => {
  const file = options.file;
  const formData = new FormData();
  formData.append('file', file);
  formData.append('model', form.model);
  formData.append('threshold', form.threshold);
  formData.append('userId', 1); // 硬编码，实际从Store获取

  loading.value = true;
  try {
    const res = await axios.post('http://localhost:8080/api/detect/image', formData);
    if (res.data.code === 200) {
      const data = res.data.data;
      currentImageUrl.value = 'http://localhost:8080/' + data.imageUrl; // 需配置静态资源映射
      
      // 等待图片加载完成后计算坐标比例 (简化处理，假设后端返回的是像素坐标)
      // 实际项目中需要根据图片显示尺寸进行缩放计算
      setTimeout(() => {
        detectionBoxes.value = data.aiData.detections;
        totalTime.value = data.aiData.inference_time;
      }, 100);
    }
  } catch (e) {
    console.error(e);
  } finally {
    loading.value = false;
  }
};

const handleUpload = () => {
  document.querySelector('input[type="file"]').click();
};

const exportPDF = () => {
  alert("调用后端生成PDF接口...");
};

const mainHerb = computed(() => {
  if (detectionBoxes.value.length === 0) return '';
  // 简单统计出现最多的
  return detectionBoxes.value[0].class; 
});
</script>

<style scoped>
.detect-container { padding: 20px; }
.control-panel { display: flex; align-items: center; margin-bottom: 20px; background: #f5f7fa; padding: 15px; border-radius: 8px; }
.result-area { display: flex; gap: 20px; }
.image-box { flex: 2; position: relative; min-height: 400px; border: 1px dashed #ccc; display: flex; justify-content: center; align-items: center; }
.canvas-wrapper { position: relative; display: inline-block; }
.canvas-wrapper img { max-width: 100%; display: block; }
.detection-box {
  position: absolute;
  border: 2px solid #00ff00;
  box-sizing: border-box;
}
.detection-box .label {
  background: #00ff00;
  color: #000;
  font-size: 12px;
  position: absolute;
  top: -20px;
  left: 0;
  padding: 2px 5px;
}
.info-panel { flex: 1; background: #fff; padding: 20px; border: 1px solid #eee; }
</style>
```

### 6. 如何运行与扩展

1.  **准备模型**: 需要使用 `ultralytics` 库收集中草药数据集（如人参、灵芝、夏枯草等），进行标注（YOLO格式），然后训练模型得到 `best.pt`。
2.  **启动 Python 服务**: `python app.py`。
3.  **启动 Java 服务**: 运行 SpringBoot 主类，确保 MySQL 连接配置正确。
4.  **启动前端**: `npm install` 然后 `npm run dev`。
5.  **关于 DeepSeek/AI助手**:
    *   在上述代码中，我在前端做了一个模拟的“AI分析”板块。
    *   **真实集成**: 在后端 Java 收到 YOLO 的检测结果（JSON）后，调用 DeepSeek 的 API，将检测结果（例如：“检测到3个人参，置信度0.9”）作为 Prompt 发送给 DeepSeek

以上文字及代码仅供参考学习使用。


