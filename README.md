# 《二手房业务后端需求文档》

## 1. 项目概述

本需求文档旨在明确二手房业务后端系统的功能、性能和技术要求。系统将采用微服务架构，以 Go 语言作为主要开发语言，并使用 MySQL、Redis 和消息队列等技术栈，提供二手房、租房和商业地产的房源信息发布、浏览、交易和用户管理等核心功能。

## 2. 项目范围

### 2.1 功能范围：

- 住宅地产（二手房与租房）的房源列表、详情、发布。
- 商业地产（出售与租赁）的房源列表、详情、发布。
- 用户模块：微信登录、经纪人认证、个人信息管理。
- 个人中心：我的发布、我的关注、浏览历史。
- 站内消息与聊天功能。

### 2.2 非功能性要求：

- **高性能**：核心接口（如房源列表）响应时间需在100ms以内。
- **高可用性**：系统应具备容错和灾备能力，关键服务可用性需达到99.9%。
- **可扩展性**：架构设计应支持未来业务增长和新服务的快速接入。
- **安全性**：遵循微信小程序安全规范，所有API调用需进行身份验证和权限校验。
- **可维护性**：代码应具备良好的可读性和可维护性，遵循 Go 语言开发规范。

## 3. 技术架构

### 3.1 技术栈：

- **开发语言**：Go
- **数据库**：MySQL 5.7
- **缓存**：Redis
- **消息队列**：RabbitMQ

### 3.2 微服务架构：

- **架构**：系统采用微服务架构，每个服务独立部署，并通过API进行通信。
- **部署**：使用 docker-compose.yaml 进行多服务部署，便于开发和测试。
- **服务列表**：
    - **Uaa (User Authentication and Authorization Service)**：用户认证与授权服务，负责用户登录、注册和权限认证。
    - **MySQL Service**：数据库服务。
    - **LDAP Service**：LDAP认证服务，用于未来企业用户登录扩展。
    - **Gateway Service**：API网关，作为所有外部请求的唯一入口，处理路由、鉴权和流量控制。
    - **Configure Service**：配置中心，用于管理微服务的动态配置。
    - **Discovery Service**：服务注册与发现中心，用于微服务间的相互调用。
    - **Property Service**：房源服务，管理所有房源相关的数据和逻辑。
    - **User Service**：用户服务，管理用户信息、个人中心相关数据和逻辑。
    - **Message Service**：消息服务，管理站内信和聊天功能。
    - ... (可根据业务发展拆分更多服务)

## 4. API 接口定义

### 4.1 住宅地产相关接口

- `GET /api/v1/houses` (二手房列表)
  - **说明**: 获取二手房列表。支持分页和筛选。 
  - **请求参数**: Query参数，如 ``page=1, size=10, city=厦门``。 
  - **请求示例**:`GET /api/v1/houses?page=1&size=10&city=厦门`
  - **返回示例**:
    ```json
    {
      "code": 0,
      "message": "success",
      "data": {
        "total_count": 100,
        "page": 1,
        "list": [
          {
            "house_id": 12345,
            "title": "联丰新城 精装西南向 满五唯一",
            "city": "厦门",
            "community_name": "联丰新城",
            "area_size": 100.01,
            "total_price": 450.00,
            "layout": "3室2厅2卫",
            "image_url": "https://cdn.example.com/images/house_12345.jpg"
          }
        ]
      }
    }
    ```
- `GET /api/v1/rentals` (租房列表)
    - **说明**: 获取租房列表。支持分页和筛选。
    - **请求参数**: Query参数，如 ``page=1, size=10, city=福州, rental_price_min=2000``。
    - **请求示例**: `GET /api/v1/rentals?page=1&size=10&city=福州&rental_price_min=2000`
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "success",
        "data": {
          "total_count": 50,
          "page": 1,
          "list": [
            {
              "rental_id": 67890,
              "title": "福满山庄 精装 业主诚意出租",
              "city": "福州",
              "community_name": "福满山庄",
              "area_size": 56.00,
              "rental_price": 3200.00,
              "layout": "2室1厅1卫",
              "image_url": "https://cdn.example.com/images/rental_67890.jpg"
            }
          ]
        }
      }
      ```

**获取二手房详情接口：**

- **接口**: `GET /api/v1/houses/{house_id}`
- **请求参数**: `house_id (房源ID，int，必填)`
- **请求示例**: `GET /api/v1/houses/12345`
- **返回示例**:
  ```json
  {
    "code": 0,
    "message": "success",
    "data": {
      "house_id": 12345,
      "user_id": 2,
      "title": "联丰新城 精装西南向 满五唯一",
      "city": "厦门",
      "community_name": "联丰新城",
      "address": "思明区联丰路123号",
      "area_size": 100.01,
      "total_price": 450.00,
      "floor_info": "15/32层",
      "decoration": "精装",
      "orientation": "西南",
      "description": "房屋描述...",
      "image_urls": [
        "https://cdn.example.com/images/house_12345_1.jpg",
        "https://cdn.example.com/images/house_12345_2.jpg"
      ],
      "is_published": true,
      "status_code": 1,
      "view_count": 150,
      "owner_info": {
        "nickname": "黄培钦",
        "avatar_url": "https://cdn.example.com/avatars/user_2.jpg"
      }
    }
  }
  ```

**获取租房详情接口：**

- **接口**: `GET /api/v1/rentals/{rental_id}`
- **请求参数**: `rental_id (房源ID，int，必填)`
- **请求示例**: `GET /api/v1/rentals/67890`
- **返回示例**:
  ```json
  {
    "code": 0,
    "message": "success",
    "data": {
      "rental_id": 67890,
      "user_id": 2,
      "title": "福满山庄 精装 业主诚意出租",
      "city": "福州",
      "community_name": "福满山庄",
      "address": "鼓楼区华屏路456号",
      "area_size": 56.00,
      "rental_price": 3200.00,
      "payment_method": "押一付三",
      "floor_info": "4/7层",
      "decoration": "精装",
      "orientation": "西南",
      "description": "房屋描述...",
      "image_urls": [
        "https://cdn.example.com/images/rental_67890_1.jpg"
      ],
      "is_published": true,
      "status_code": 1,
      "view_count": 75,
      "owner_info": {
        "nickname": "黄培钦",
        "avatar_url": "https://cdn.example.com/avatars/user_2.jpg"
      }
    }
  }
  ```

**发布二手房接口：**

- **接口**: `POST /api/v1/houses/publish`
- **请求参数**: 参见 5.2 发布房源核心逻辑 中的字段定义。
- **请求示例**:
  ```json
  {
    "title": "阳光海岸海景别墅",
    "city": "厦门",
    "property_type": "住宅",
    "identity": "房东直卖",
    "community_name": "阳光海岸",
    "address": "思明区环岛路",
    "area_size": 350.50,
    "total_price": 2500.00,
    "floor_info": "地上2层",
    "decoration": "豪华",
    "orientation": "南北",
    "image_urls": [
      "https://cdn.example.com/images/new_house_1.jpg",
      "https://cdn.example.com/images/new_house_2.jpg"
    ],
    "description": "一线海景，带私人花园和泳池。"
  }
  ```
- **返回示例：**
  ```json
  {
    "code": 0,
    "message": "房源发布成功",
    "data": {
      "house_id": 54321,
      "status": "审核中"
    }
  }
    ```

**发布租房接口：**

- **接口**: `POST /api/v1/rentals/publish`
- **请求参数**: 参见 5.2 发布房源核心逻辑 中的字段定义。
- **请求示例**:
  ```json
  {
    "title": "市中心单身公寓急租",
    "city": "福州",
    "property_type": "住宅",
    "identity": "房东直租",
    "community_name": "市中心公寓",
    "address": "鼓楼区八一七北路",
    "area_size": 45.00,
    "rental_price": 4000.00,
    "payment_method": "押二付一",
    "floor_info": "20/30层",
    "decoration": "精装",
    "orientation": "朝南",
    "image_urls": [
      "https://cdn.example.com/images/new_rental_1.jpg"
    ],
    "description": "交通便利，拎包入住。"
  }
  ```
- **返回示例：**
  ```json
  {
    "code": 0,
    "message": "房源发布成功",
    "data": {
      "rental_id": 98765,
      "status": "审核中"
    }
  }
  ```

### 4.2 商业地产相关接口

- `GET /api/v1/commercial/for-sale` (商办出售列表)
  - **请求示例**: `GET /api/v1/commercial/for-sale?city=北京`
  - **返回示例**:
    ```json
    {
    "code": 0,
    "message": "success",
    "data": {
        "total_count": 80,
        "page": 1,
        "list": [
            {
                "property_id": 2001,
                "title": "CBD核心区写字楼出售",
                "city": "北京",
                "area_size": 500.00,
                "total_price": 3000.00,
                "community_name": "国贸大厦",
                "image_url": "https://cdn.example.com/images/commercial_sale_1.jpg"
            }
           ]
        }
    }
    ```
- `GET /api/v1/commercial/for-rent` (商办租赁列表)
    - **请求示例**:
      ```http
      GET /api/v1/commercial/for-rent?city=上海
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "success",
        "data": {
          "total_count": 120,
          "page": 1,
          "list": [
            {
              "property_id": 2002,
              "title": "南京路商铺出租",
              "city": "上海",
              "area_size": 80.00,
              "rental_price": 50000.00,
              "community_name": "南京路步行街",
              "image_url": "https://cdn.example.com/images/commercial_rent_1.jpg"
            }
          ]
        }
      }
      ```
**获取商办出售详情接口：**
- **接口**：`GET /api/v1/commercial/for-sale/2001`
- **请求示例**:
  ```http
  GET /api/v1/commercial/for-sale/2001
  ```
- **返回示例**:
  ```json
  {
    "code": 0,
    "message": "success",
    "data": {
      "property_id": 2001,
      "user_id": 1,
      "title": "CBD核心区写字楼出售",
      "listing_type": "for_sale",
      "city": "北京",
      "community_name": "国贸大厦",
      "address": "朝阳区国贸路",
      "area_size": 500.00,
      "total_price": 3000.00,
      "description": "描述...",
      "image_urls": ["..."],
      "is_published": true,
      "status_code": 1,
      "view_count": 250
    }
  }
  ```
**获取商办出租详情接口：**

- **接口**：`GET /api/v1/commercial/for-rent/{property_id}`
- **请求示例**:
    ```http
    GET /api/v1/commercial/for-rent/2002
    ```
- **返回示例**:
  ```json
  {
    "code": 0,
    "message": "success",
    "data": {
      "property_id": 2002,
      "user_id": 1,
      "title": "南京路商铺出租",
      "listing_type": "for_rent",
      "city": "上海",
      "community_name": "南京路步行街",
      "address": "黄浦区南京路",
      "area_size": 80.00,
      "rental_price": 50000.00,
      "payment_method": "押三付一",
      "property_fee": 25.0,
      "floor_height": 3.2,
      "width_and_depth": "8.5米 x 12米",
      "description": "描述...",
      "image_urls": ["..."],
      "is_published": true,
      "status_code": 1,
      "view_count": 180
    }
  }
  ```

**发布商办出售接口：**

- **接口**：`POST /api/v1/commercial/for-sale/publish`
- **请求示例**:
  ```json
  {
    "title": "金融中心甲级写字楼出售",
    "city": "深圳",
    "property_type": "商业办公",
    "identity": "代理服务",
    "community_name": "金融中心",
    "address": "福田区中心路",
    "area_size": 800.00,
    "total_price": 6000.00,
    "description": "高端写字楼，适合企业总部办公。"
  }
  ```
- **返回示例**:
  ```json
  {
    "code": 0,
    "message": "房源发布成功",
    "data": {
      "property_id": 3001,
      "status": "审核中"
    }
  }
  ```

**发布商办租赁接口：**

- **接口**：`POST /api/v1/commercial/for-rent/publish`
- **请求示例**:
   ```json
   {
     "title": "高新科技园独栋办公楼租赁",
     "city": "杭州",
     "property_type": "商业办公",
     "identity": "房东直租",
     "community_name": "高新科技园",
     "address": "西湖区文一路",
     "area_size": 1200.00,
     "rental_price": 80000.00,
     "payment_method": "押二付六",
     "property_fee": 15.0,
     "floor_height": 4.5,
     "width_and_depth": "25米 x 30米",
     "description": "独栋办公，环境优美，配套齐全。"
   }
   ```
- **返回示例**:
  ```json
  {
    "code": 0,
    "message": "房源发布成功",
    "data": {
      "property_id": 3002,
      "status": "审核中"
    }
  }
  ```

### 4.3 通用接口

- **接口**：`POST /api/v1/publish/upload-images` (图片上传接口)
- **请求参数**：image_file (文件流)
- **请求示例**:
   ```http
   POST /api/v1/commercial/upload-image
   Content-Type: multipart/form-data; boundary=boundary

   --boundary
   Content-Disposition: form-data; name="image_file"; filename="my_house.jpg"
   Content-Type: image/jpeg

   ...image binary data...
   --boundary--
   ```
- **返回示例**:
  ```json
  {
    "code": 0,
    "message": "success",
    "data": {
      "image_url": "https://cdn.example.com/images/new_house_temp_1.jpg"
    }
  }
  ```

### 4.4 消息中心相关接口

- `GET /api/v1/messages` (获取消息列表)
   - **说明**: 获取系统消息或通知列表。
   - **请求示例**:
 ```http
 GET /api/v1/messages
 ```
  - **返回示例**:
  ```json
  {
    "code": 0,
    "message": "success",
    "data": [
      {
        "message_id": 1,
        "type": "system",
        "title": "您的房源已通过审核",
        "content": "恭喜您，房源'联丰新城'已通过审核，现已发布。",
        "is_read": false,
        "created_at": "2024-08-24T10:00:00Z"
      }
    ]
  }
  ```
- `GET /api/v1/conversations` (获取聊天会话列表)
    - **说明**: 获取当前用户的所有聊天会话列表。
    - **请求示例**:
      ```http
      GET /api/v1/conversations
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "success",
        "data": [
          {
            "conversation_id": 101,
            "last_message": "您好，这个点的契税是多少？",
            "last_message_time": "2024-08-24T10:00:00Z",
            "unread_count": 1,
            "other_user": {
              "user_id": 2,
              "nickname": "黄培钦",
              "avatar_url": "https://cdn.example.com/avatars/user_2.jpg"
            }
          }
        ]
      }
      ```
- `GET /api/v1/conversations/{conversation_id}/messages` (获取聊天记录)
    - **说明**: 获取某个会话的聊天历史记录。
    - **请求示例**:
      ```http
      GET /api/v1/conversations/101/messages
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "success",
        "data": [
          {
            "message_id": 1001,
            "sender_id": 3,
            "receiver_id": 2,
            "content": "您好，这个点的契税是多少？",
            "timestamp": "2024-08-24T09:58:00Z",
            "type": "text"
          },
          {
            "message_id": 1002,
            "sender_id": 2,
            "receiver_id": 3,
            "content": "请问是哪个房源？",
            "timestamp": "2024-08-24T10:00:00Z",
            "type": "text"
          }
        ]
      }
      ```
- `POST /api/v1/conversations/{conversation_id}/messages` (发送消息)
    - **说明**: 发送新消息到指定会话。此接口主要用于发送离线消息或作为聊天会话的初始化。对于实时聊天，请参考下面的 WebSocket 协议。
    - **请求示例**:
      ```json
      {
        "receiver_id": 2,
        "content": "我对此房源很感兴趣。",
        "type": "text"
      }
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "消息已发送",
        "data": {
          "message_id": 1003
        }
      }
      ```
### 4.5 用户模块相关接口

**微信登录接口：**

- **接口**：`POST /api/v1/users/wechat/login`
- **请求示例**:
   ```json
   {
     "code": "wx-auth-code-123",
     "encrypted_data": "encrypted-user-data-xyz",
     "iv": "iv-vector-abc"
   }
   ```
- **返回示例**:
  ```json
  {
    "code": 0,
    "message": "success",
    "data": {
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "user_id": 3,
      "user_info": {
        "nickname": "用户5fdd5",
        "avatar_url": "https://cdn.example.com/avatars/user_3.jpg"
      }
    }
  }
  ```

**微信手机号登录接口：**

- **接口**：`POST /api/v1/users/wechat/phone-login`
- **请求示例**:
    ```json
    {
      "code": "wx-auth-code-123",
      "encrypted_data": "encrypted-phone-data-xyz",
      "iv": "iv-vector-abc"
    }
    ```
- **返回示例**:
  ```json
  {
    "code": 0,
    "message": "success",
    "data": {
      "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
      "user_id": 3,
      "user_info": {
        "nickname": "用户5fdd5",
        "phone_number": "157****2915"
      }
    }
  }
  ```
- `POST /api/v1/users/agent-certification` (经纪人认证接口)
  - **请求示例**:
   ```json
   {
     "real_name": "张三",
     "id_card": "440101199001011234",
     "agency_name": "XX房产公司"
   }
   ```
  - **返回示例**:
  ```json
  {
    "code": 0,
    "message": "认证信息已提交，等待审核",
    "data": {
      "user_id": 1,
      "agent_status": 2
    }
  }
  ```
- `GET /api/v1/users/{user_id}/my-listings` (获取我的发布列表接口)
   - **请求示例**:
```http
GET /api/v1/users/2/my-listings
```
  - **返回示例**:
  ```json
  {
    "code": 0,
    "message": "success",
    "data": [
      {
        "id": 1,
        "type": "二手房",
        "title": "联丰新城 精装西南向 满五唯一",
        "status_code": 1
      },
      {
        "id": 3,
        "type": "租房",
        "title": "福满山庄 精装 业主诚意出租",
        "status_code": 2
      }
    ]
  }
  ```
- `GET /api/v1/users/{user_id}/my-favorites` (获取用户收藏的房源列表)
    - **请求示例**:
      ```http
      GET /api/v1/users/3/my-favorites
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "success",
        "data": [
          {
            "favorite_id": 10,
            "property_id": 1,
            "property_type": "house",
            "title": "联丰新城 精装西南向 满五唯一"
          }
        ]
      }
      ```
- `GET /api/v1/users/{user_id}/browsing-history` (获取用户浏览历史)
    - **请求示例**:
      ```http
      GET /api/v1/users/3/browsing-history
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "success",
        "data": [
          {
            "property_id": 5,
            "property_type": "house",
            "title": "福满山庄 精装西南向 满五唯一",
            "last_view_date": "2024-08-24T09:00:00Z"
          }
        ]
      }
      ```
- `POST /api/v1/users/logout` (用户注销接口)
    - **请求示例**:
      ```http
      POST /api/v1/users/logout
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "注销成功"
      }
      ```
- `POST /api/v1/users/profile` (更新个人信息接口)
    - **请求示例**:
      ```json
      {
        "nickname": "新昵称",
        "bio": "新的个人简介"
      }
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "用户信息更新成功"
      }
      ```
- `POST /api/v1/listings/unpublish/{listing_id}` (下架房源接口)
    - **请求示例**:
      ```http
      POST /api/v1/listings/unpublish/1
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "房源已成功下架"
      }
      ```
- `POST /api/v1/listings/unpublish/{listing_id}` (下架房源接口)
    - **请求示例**:
      ```http
      POST /api/v1/listings/unpublish/1
      ```
      > 请求体为空
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "房源已成功下架"
      }
      ```
### 4.6 产品相关接口

- `GET /api/v1/products` (获取产品列表)
    - **权限**: USER
    - **请求示例**:
      ```http
      GET /api/v1/products
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "success",
        "data": [
          {
            "product_id": 1,
            "product_name": "房源管理系统"
          }
        ]
      }
      ```

- `POST /api/v1/products` (新增产品)
    - **权限**: EDITOR
    - **请求示例**:
      ```json
      {
        "product_name": "用户画像分析系统"
      }
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "产品新增成功",
        "data": {
          "product_id": 2
        }
      }
      ```

- `PUT /api/v1/products/{product_id}` (修改产品)
    - **权限**: EDITOR
    - **请求参数**: `product_name` (string, 产品名)
    - **请求示例**:
      ```json
      {
        "product_name": "客户关系管理系统"
      }
      ```
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "产品信息更新成功"
      }
      ```

- `DELETE /api/v1/products/{product_id}` (删除产品)
    - **权限**: EDITOR
    - **请求示例**:
      ```http
      DELETE /api/v1/products/2
      ```
      > 请求体为空
    - **返回示例**:
      ```json
      {
        "code": 0,
        "message": "产品删除成功"
      }
      ```


## 5. 业务逻辑与规则

### 5.1 权限管理

**角色定义：**

- **USER**：拥有查看产品列表的权限。
- **EDITOR**：拥有添加、修改、删除产品的权限，并继承 USER 的所有权限。
- **PRODUCT_ADMIN**：拥有 EDITOR 和 USER 的所有权限，是最高权限角色。

**权限校验：**

- 后端在接收到对产品服务的请求时，必须从用户的认证凭证中解析出用户角色。
- 对于每个产品相关的API，后端必须校验当前用户的角色是否满足最低权限要求。
- 例如，对于添加产品的接口 (`POST /api/v1/products`)，只有角色为 EDITOR 或 PRODUCT_ADMIN 的用户才能成功调用。

### 5.2 发布房源核心逻辑：

- **用户登录**：所有发布操作都必须先进行用户登录验证。
- **业务分类**：根据用户选择的“分类”和“身份”，后端应调用不同的接口。
- **数据字段**：后端需接收并校验以下必填字段：
    - city (string)
    - property_type (string, 住宅 或 商业办公)
    - identity (string, 房东直卖 或 代理服务)
    - community_name (string, 小区名)
    - address (string)
    - area_size (float)
    - floor_info (string)
    - decoration (string)
    - orientation (string)
    - image_urls (string array, 图片URL)
    - description (string, 房屋说明)
- **新增字段（发布出租）**：
    - rental_price (float, 租金)
    - payment_method (string, 付款方式)
- **新增字段（发布商办出售）**：
    - total_price (float, 总价)
- **新增字段（发布商办租赁）**：
    - rental_price (float, 租金)
    - payment_method (string, 付款方式)
    - property_fee (float, 物业费)
    - floor_height (float, 层高)
    - width_and_depth (string, 开间进深)
- **图片上传**：图片上传应单独通过 `POST /api/v1/publish/upload-images` 接口实现，返回图片URL，前端将URL列表随主表单一起提交。
- **数据校验**：后端需对所有字段进行格式和合法性校验。

### 5.3 消息中心核心逻辑：

- **消息类型**：消息分为系统消息和用户间聊天。
- **未读消息**：后端需维护每条消息的已读状态。
- **聊天功能**：
    - **会话列表**：按最后一条消息的时间倒序排列。
    - **实时通信**：建议使用 WebSocket 实现实时消息推送。
    - **多种消息类型**：后端需支持文本、图片、结构化房源卡片等多种消息内容。

### 5.4 用户模块核心逻辑：

- **登录注册**：
    - **微信登录**：后端需通过微信提供的 API，解密前端传递的加密数据，获取 openid, unionid, avatar_url 和手机号，并生成 JWT 作为登录凭证。
    - **权限管理**：未登录用户只能浏览房源信息，所有涉及数据修改和个人信息的模块需登录后才能使用。
- **经纪人认证**：用户提交认证信息后，后端进行审核，并更新用户的 is_agent 和 agent_status 字段。
- **我的发布/我的关注**：后端根据用户ID返回其已发布的房源和已关注的房源列表。
- **浏览历史**：后端记录用户的浏览足迹，并支持按日期倒序返回。

## 5.5 WebSocket 实时通信协议

**概述**：  
客户端通过 WebSocket 连接到后端，实现即时聊天和实时通知。所有实时消息的发送和接收都应通过此协议进行。

**连接地址**: `wss://<your_domain>/ws/v1/chat`
**认证协议：**
   - 客户端连接后，必须在10秒内发送认证消息，否则服务器将断开连接。 
   - **认证消息格式**

```json
{
  "type": "auth",
  "payload": {
    "token": "你的JWT认证令牌"
  }
}
```
   - **认证成功响应**:
```json
{
  "type": "auth_success",
  "payload": {
    "user_id": 3,
    "message": "认证成功"
  }
}
```
   - **认证失败响应**:
```json
{
  "type": "auth_error",
  "payload": {
    "code": 401,
    "message": "认证失败或令牌无效"
  }
}
```
- **消息类型 (Message Types)**:
   - `chat_message`: 用于发送和接收文本、图片等聊天消息。 
   - `read_receipt`: 用于发送消息已读回执。 
   - `status_update`: 用于通知用户在线状态或打字状态。
- **消息格式**
  - `chat_message` (发送/接收)
```json
{
  "type": "chat_message",
  "payload": {
    "sender_id": 3,
    "receiver_id": 2,
    "conversation_id": 101,
    "content": "我对此房源很感兴趣。",
    "message_type": "text",
    "timestamp": "2024-08-24T10:30:00Z"
  }
}
```
  - `read_receipt` (已读回执)
    - **说明**: 客户端接收到新消息后，应发送此回执，服务器将更新消息状态。
    - **格式**
```json
{
  "type": "read_receipt",
  "payload": {
    "message_id": 1004,
    "conversation_id": 101,
    "read_at": "2024-08-24T10:31:00Z"
  }
}
```

 - `status_update` (状态更新)
    -  **说明**: 用于通知对方“正在输入”或“在线”状态。
    - **格式**
```json
{
  "type": "status_update",
  "payload": {
    "user_id": 3,
    "status": "typing", // 可选值: "online", "typing", "offline"
    "conversation_id": 101
  }
}
```
- **断线重连**： 客户端需实现断线重连机制，并在重新连接后发送认证消息。


## 6. 数据模型与数据库结构

### 6.1 数据模型总览：

- User (用户)
- Role (角色)
- UserRole (用户角色关联)
- House (二手房)
- Rental (住宅租房)
- CommercialProperty (商业地产)
- Favorite (关注)
- BrowsingHistory (浏览历史)
- ListingStatus (房源状态)
- conversations (会话表)
- messages (消息表)

### 6.2 MySQL 数据库表结构定义：

**users 表：**

```sql
CREATE TABLE `users` (
  `user_id` INT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `wechat_openid` VARCHAR(128) NOT NULL UNIQUE COMMENT '微信OpenID',
  `wechat_unionid` VARCHAR(128) NOT NULL UNIQUE COMMENT '微信UnionID',
  `phone_number` VARCHAR(32) NOT NULL UNIQUE COMMENT '手机号',
  `avatar_url` VARCHAR(255) COMMENT '用户头像URL',
  `nickname` VARCHAR(64) COMMENT '用户昵称',
  `is_agent` BOOLEAN NOT NULL DEFAULT FALSE COMMENT '是否为经纪人',
  `agent_status` TINYINT NOT NULL DEFAULT 1 COMMENT '经纪人认证状态: 1=未认证, 2=审核中, 3=已认证',
  `account_status` TINYINT NOT NULL DEFAULT 1 COMMENT '账户状态: 1=正常, 2=冻结',
  `bio` TEXT COMMENT '个人简介',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`user_id`),
  INDEX idx_phone_number (`phone_number`),
  INDEX idx_wechat_unionid (`wechat_unionid`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户表';
```

**roles 表：**

```sql
CREATE TABLE `roles` (
  `role_id` INT NOT NULL AUTO_INCREMENT COMMENT '角色ID',
  `role_name` VARCHAR(32) NOT NULL UNIQUE COMMENT '角色名称',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`role_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='角色表';
```

**user_roles 表：**
```sql
CREATE TABLE `user_roles` (
  `user_id` INT NOT NULL COMMENT '用户ID',
  `role_id` INT NOT NULL COMMENT '角色ID',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`user_id`, `role_id`),
  FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`) ON DELETE CASCADE,
  FOREIGN KEY (`role_id`) REFERENCES `roles` (`role_id`) ON DELETE CASCADE
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户角色关联表';
```

**houses 表（二手房）：**
```sql
CREATE TABLE `houses` (
  `house_id` INT NOT NULL AUTO_INCREMENT COMMENT '房源ID',
  `user_id` INT NOT NULL COMMENT '发布者ID',
  `title` VARCHAR(255) NOT NULL COMMENT '房源标题',
  `city` VARCHAR(64) NOT NULL COMMENT '城市',
  `community_name` VARCHAR(128) NOT NULL COMMENT '小区名',
  `address` VARCHAR(255) NOT NULL COMMENT '详细地址',
  `area_size` FLOAT NOT NULL COMMENT '建筑面积',
  `total_price` DECIMAL(10, 2) NOT NULL COMMENT '总价',
  `floor_info` VARCHAR(64) COMMENT '楼层信息',
  `decoration` VARCHAR(64) COMMENT '装修情况',
  `orientation` VARCHAR(32) COMMENT '房屋朝向',
  `description` TEXT COMMENT '房屋描述',
  `image_urls` JSON COMMENT '图片URLs',
  `is_published` BOOLEAN NOT NULL DEFAULT TRUE COMMENT '是否发布',
  `status_code` TINYINT NOT NULL DEFAULT 1 COMMENT '状态码: 1=展示中, 2=已下架, 3=审核中, 4=已售出',
  `view_count` INT NOT NULL DEFAULT 0 COMMENT '浏览次数',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`house_id`),
  FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`),
  INDEX idx_city_area (`city`, `area_size`),
  INDEX idx_total_price (`total_price`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='二手房源表';
```

**rentals 表（住宅租房）：**
```sql
CREATE TABLE `rentals` (
  `rental_id` INT NOT NULL AUTO_INCREMENT COMMENT '房源ID',
  `user_id` INT NOT NULL COMMENT '发布者ID',
  `title` VARCHAR(255) NOT NULL COMMENT '房源标题',
  `city` VARCHAR(64) NOT NULL COMMENT '城市',
  `community_name` VARCHAR(128) NOT NULL COMMENT '小区名',
  `address` VARCHAR(255) NOT NULL COMMENT '详细地址',
  `area_size` FLOAT NOT NULL COMMENT '建筑面积',
  `rental_price` DECIMAL(10, 2) NOT NULL COMMENT '租金',
  `payment_method` VARCHAR(64) COMMENT '付款方式',
  `floor_info` VARCHAR(64) COMMENT '楼层信息',
  `decoration` VARCHAR(64) COMMENT '装修情况',
  `orientation` VARCHAR(32) COMMENT '房屋朝向',
  `description` TEXT COMMENT '房屋描述',
  `image_urls` JSON COMMENT '图片URLs',
  `is_published` BOOLEAN NOT NULL DEFAULT TRUE COMMENT '是否发布',
  `status_code` TINYINT NOT NULL DEFAULT 1 COMMENT '状态码: 1=展示中, 2=已下架, 3=审核中, 4=已租出',
  `view_count` INT NOT NULL DEFAULT 0 COMMENT '浏览次数',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`rental_id`),
  FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`),
  INDEX idx_city_area (`city`, `area_size`),
  INDEX idx_rental_price (`rental_price`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='住宅租房表';
```

**commercial_properties 表（商业地产出售/租赁）：**
```sql
CREATE TABLE `commercial_properties` (
  `property_id` INT NOT NULL AUTO_INCREMENT COMMENT '房源ID',
  `user_id` INT NOT NULL COMMENT '发布者ID',
  `title` VARCHAR(255) NOT NULL COMMENT '房源标题',
  `listing_type` ENUM('for_sale', 'for_rent') NOT NULL COMMENT '房源类型',
  `city` VARCHAR(64) NOT NULL COMMENT '城市',
  `community_name` VARCHAR(128) COMMENT '小区/大厦名',
  `address` VARCHAR(255) NOT NULL COMMENT '详细地址',
  `area_size` FLOAT NOT NULL COMMENT '建筑面积',
  `total_price` DECIMAL(10, 2) COMMENT '总价 (出售)',
  `rental_price` DECIMAL(10, 2) COMMENT '租金 (租赁)',
  `payment_method` VARCHAR(64) COMMENT '付款方式 (租赁)',
  `property_fee` FLOAT COMMENT '物业费',
  `floor_height` FLOAT COMMENT '层高',
  `width_and_depth` VARCHAR(64) COMMENT '开间进深',
  `description` TEXT COMMENT '房屋描述',
  `image_urls` JSON COMMENT '图片URLs',
  `is_published` BOOLEAN NOT NULL DEFAULT TRUE COMMENT '是否发布',
  `status_code` TINYINT NOT NULL DEFAULT 1 COMMENT '状态码: 1=展示中, 2=已下架, 3=审核中, 4=已售/租出',
  `view_count` INT NOT NULL DEFAULT 0 COMMENT '浏览次数',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`property_id`),
  FOREIGN KEY (`user_id`) REFERENCES `users` (`user_id`),
  INDEX idx_listing_type (`listing_type`),
  INDEX idx_city_area (`city`, `area_size`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='商业地产表';
```

**favorites 表：**
```sql
CREATE TABLE `favorites` (
  `favorite_id` INT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `user_id` INT NOT NULL COMMENT '用户ID',
  `property_id` INT NOT NULL COMMENT '房源ID',
  `property_type` VARCHAR(32) NOT NULL COMMENT '房源类型: house, rental, commercial_sale, commercial_rent',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`favorite_id`),
  INDEX idx_user_property (`user_id`, `property_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='用户关注表';
```

**browsing_histories 表：**
```sql
CREATE TABLE `browsing_histories` (
  `history_id` INT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `user_id` INT NOT NULL COMMENT '用户ID',
  `property_id` INT NOT NULL COMMENT '房源ID',
  `property_type` VARCHAR(32) NOT NULL COMMENT '房源类型: house, rental, commercial_sale, commercial_rent',
  `last_view_date` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '最后浏览时间',
  PRIMARY KEY (`history_id`),
  INDEX idx_user_view_date (`user_id`, `last_view_date` DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='浏览历史表';
```

**listing_statuses 表：**
```sql
CREATE TABLE `listing_statuses` (
  `status_id` INT NOT NULL AUTO_INCREMENT COMMENT '主键ID',
  `property_id` INT NOT NULL COMMENT '房源ID',
  `property_type` VARCHAR(32) NOT NULL COMMENT '房源类型',
  `status_code` TINYINT NOT NULL COMMENT '状态码: 1=展示中, 2=已下架, 3=审核中, 4=已售/租出',
  `update_time` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '状态更新时间',
  PRIMARY KEY (`status_id`),
  INDEX idx_property_status (`property_id`, `status_code`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='房源状态表';
```

**conversations 表：**
```sql
CREATE TABLE `conversations` (
  `conversation_id` INT NOT NULL AUTO_INCREMENT COMMENT '会话ID',
  `user_one_id` INT NOT NULL COMMENT '用户一ID',
  `user_two_id` INT NOT NULL COMMENT '用户二ID',
  `last_message_id` INT COMMENT '最后一条消息ID',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  `updated_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP COMMENT '更新时间',
  PRIMARY KEY (`conversation_id`),
  UNIQUE INDEX idx_users_unique (`user_one_id`, `user_two_id`),
  FOREIGN KEY (`user_one_id`) REFERENCES `users` (`user_id`),
  FOREIGN KEY (`user_two_id`) REFERENCES `users` (`user_id`)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='聊天会话表';
```

**messages 表：**
```sql
CREATE TABLE `messages` (
  `message_id` INT NOT NULL AUTO_INCREMENT COMMENT '消息ID',
  `conversation_id` INT NOT NULL COMMENT '所属会话ID',
  `sender_id` INT NOT NULL COMMENT '发送者ID',
  `receiver_id` INT NOT NULL COMMENT '接收者ID',
  `content` TEXT NOT NULL COMMENT '消息内容',
  `message_type` VARCHAR(32) NOT NULL COMMENT '消息类型: text, image, listing',
  `is_read` BOOLEAN NOT NULL DEFAULT FALSE COMMENT '是否已读',
  `created_at` DATETIME NOT NULL DEFAULT CURRENT_TIMESTAMP COMMENT '创建时间',
  PRIMARY KEY (`message_id`),
  FOREIGN KEY (`conversation_id`) REFERENCES `conversations` (`conversation_id`) ON DELETE CASCADE,
  FOREIGN KEY (`sender_id`) REFERENCES `users` (`user_id`),
  FOREIGN KEY (`receiver_id`) REFERENCES `users` (`user_id`),
  INDEX idx_conversation_id_created_at (`conversation_id`, `created_at` DESC)
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4 COMMENT='聊天消息表';
```


