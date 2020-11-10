# Workshop - ECS on Fargate 的簡單體驗
**目的：** 快速了解 _Elastic Container Service (ECS)_ on _Fargate_ 的操作，感受 AWS 所提供的全託管無伺服器容器管理

***

## 事前作業：
啟動 AWS 管理控制台 (AWS Console)

## 第一部分： 建立負載平衡器 (Load Balancer)
1. 於 _尋找服務_ 搜尋 `ec2` ，進入 _Elastic Compute Cloud_ 管理畫面
2. 於 _左方功能列_ 點擊 `負載平衡 > 負載平衡器` ，隨後在 _右方管理畫面_ 點擊 `Create Load Balancer` 以建立 _ECS_ 所需的 _負載平衡器_
3. 於 _Application Load Balancer_ 區塊點擊 `Create` 以建立應用 (L7) 負載平衡器
4. 於 _Name_ 輸入 `ecsworkshop-loadbalancer` 、 _Scheme_ 選擇 `internet-facing` 、 _VPC_ 選擇 `預設的 VPC` 、 _Availability Zones
_ 勾選 `多組 subnet (例如所有) ` 讓 _負載平衡器_ 可以分散流量至多個 _AZs (Availability Zones)_ 以滿足HA需求，其餘部分暫保持為預設值，接著在 _管理畫面右下方_ 點擊 `Next: Configure Security Settings`
5. 於 _管理畫面右下方_ 點擊 `Next: Configure Security Group`
6. 選擇 `default` 的 _Security Group_，接著在 _管理畫面右下方_ 點擊 `Next: Configure Routing`
7. 於 _Name_ 輸入 `ecsworkshop-loadbalancer-tg`， _Target Type_ 選擇 `IP` ，其餘部分可保持為預設值，接著在 _管理畫面右下方_ 點擊 `Next: Register Targets`
8. 之後將由 _ECS_ 進行容器於 _負載平衡器_ 的註冊，故保持為預設值，接著在 _管理畫面右下方_ 點擊 `Next: Review`
9. 上述完成後，即可至 _管理畫面右下方_ 點擊 `Create` 
10. 當畫面出現 `Successfully created load balancer` 並且所有訊息區塊顯示為綠色，即表示完成 _負載平衡器_ 的建立，接著在 _管理畫面右下方_ 點擊 `Close` 回到 _負載平衡器_ 清單
11. 複製 _負載平衡器_ 的 **DNS Name** (例如：ecsworkshop-loadbalancer-1738928281.us-east-1.elb.amazonaws.com)，以供後續使用

## 第二部分： 建立 ECS Cluster
1. 點擊 _左上方服務_ 搜尋 `ecs` ，進入 _Elastic Container Service_ 管理畫面
2. 於 _左方功能列_ 點擊 `Amazon ECS > Clusters` ，隨後在 _右方管理畫面_ 點擊 `Create Cluster` 以建立 _ECS_ 的容器管理叢集
3. 選擇 `Network only ... Powered by AWS Fargate` 區塊後，接著在 _管理畫面右下方_ 點擊 `Next step`
4. 於 _Cluster name_ 欄位輸入欲設定的叢集名稱 (例如：`ecsworkshop`) ，其餘部分暫保持為預設值，接著在 _管理畫面右下方_ 點擊 `Create`
5. 當畫面出現 `ECS status - 1 of 1 complete ecsworkshop` 並且所有訊息區塊顯示為綠色，即表示完成 _ECS Cluster_ 的管理叢集建立，接著在 _管理畫面上方_ 點擊 `View Cluster` 以檢視建立的叢集 

## 第三部分： 建立 ECS Task Definition
1. 於 _左方功能列_ 點擊 `Amazon ECS > Task Definitions` ，隨後在 _右方管理畫面_ 中點擊 `Create new Task Definition` 以定義 _ECS_ 的容器任務定義
2. 於 _Select launch type compatibility_ 選擇 `FARGATE`，接著在 _管理畫面右下方_ 點擊 `Next step`
3. 於 _Task Definition Name_ 中輸入欲設定的任務名稱 (例如：`ecsworkshop-task`) 、 _Task Role_ 選擇 `None` 、 _Task execution role_ 選擇 `Create new role` 、 _Task memory (GB)_ 依需求自行選擇 (例如：`0.5GB`) 、 _Task CPU (vCPU)_ 依需求自行選擇 (例如：`0.25vCPU`) ，接著點擊 `Add container` 進入 _容器建立畫面_
4. 於 _Container name_ 輸入欲設定的容器名稱 (例如：`ecsworkshop-container`) 、 _Image_ 中輸入 `nginx` 、 _Port mappings
_ 輸入 `80` `tcp` 、 其餘部分可保持為預設值，接著在 _容器建立畫面右下方_ 點擊 `Add`
5. 上述完成後，即可至 _管理畫面右下方_ 點擊 `Create`
6. 當畫面出現 `Task definition status - 3 of 3 completed` 並且所有訊息區塊顯示為綠色，即表示完成 _ECS Task Definition_ 的容器任務建立，接著在 _管理畫面右下方_ 點擊 `View task definition` 以檢視建立的容器任務定義

## 第四部分： 建立 ECS Services
1. 於 _左方功能列_ 點擊 `Amazon ECS > Clusters` ，隨後在 _右方管理畫面_ 點擊進入剛建立好的管理叢集 (例如：`ecsworkshop`)
2. 於 _管理畫面下方_ 的 _Servies_ 頁籤點擊 `Create`，進入 _Service_ 的配置步驟
3. 於 _Launch Type_ 選擇 `FARGATE` 、 _Task Definition_ 選擇剛建立好的容器任務定義 (例如：`ecsworkshop-task`) 、 _Service Name_ 輸入 `ecsworkshop-service` 、 _Number of tasks_ 輸入 `1` ，接著在 _管理畫面右下方_ 點擊 `Next step`
4. 選擇預設可選的 _Cluster VPC_ 、 _Subnets_ 可選入 `多組 subnet (例如所有)` 讓容器可以分散部署在多個 _AZs (Availability Zones)_ 以滿足 HA 需求、 _Load balancer type_ 選擇 `Application Load Balancer` 、於 _Container name : port_ 右方點擊 `Add to load balancer` 、 _Production listener port
_ 選擇 `80:HTTP` 、 _Target group name_ 選擇 `ecsworkshop-loadbalancer-tg` ， 其餘部分暫保持為預設值，接著在 _管理畫面右下方_ 點擊 `Next step`
5. 暫時不調整 _Auto Scaling_ 策略，在 _管理畫面右下方_ 點擊 `Next step`
6. 上述完成後，即可至 _管理畫面右下方_ 點擊 `Create Service`
7. 當畫面中出現 `ECS Service status - 1 of 1 completed` 並且所有訊息區塊顯示為綠色，即表示完成 _ECS Service_ 的容器服務建立，接著在 _管理畫面右下方_ 點擊 `View service` 以檢視建立的容器服務
8. 在 _Tasks_ 頁籤中即可看到運行中的 _Container_

## 第五部分： 手動調整 Container 運行數量

## 第六部分： 使用 Auto Scaling 動態調整 Container 運行數量