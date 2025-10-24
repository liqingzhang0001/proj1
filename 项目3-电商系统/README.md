# 项目3：电商系统 - 用Cursor+AI开发完整电商平台

**基于GitHub项目：nextjs-ecommerce**

---

## 📋 项目概述

### 🎯 项目目标

通过分析GitHub上的电商系统项目，学习如何用Cursor+AI快速开发一个功能完整的电商平台。

### 🔧 技术栈

- **前端框架**：Next.js 14 + TypeScript
- **UI组件库**：Tailwind CSS + Headless UI
- **状态管理**：Zustand + React Query
- **数据库**：PostgreSQL + Prisma
- **支付系统**：Stripe
- **缓存系统**：Redis
- **文件存储**：Cloudinary
- **搜索系统**：Algolia
- **部署平台**：Vercel + Railway

### ✨ 功能特点

- 🛍️ 商品浏览和搜索
- 🛒 购物车管理
- 💳 支付系统集成
- 👤 用户注册和登录
- 📦 订单管理系统
- 🏪 商家后台管理
- 📊 数据分析仪表板
- 🔍 商品搜索和筛选
- 📱 响应式设计
- 🌐 多语言支持

---

## 🚀 快速开始

### 环境要求

- Node.js 18+
- PostgreSQL 15+
- Redis 7+
- Stripe账户
- Cursor编辑器

### 项目初始化

```bash
# 克隆项目模板
git clone https://github.com/example/nextjs-ecommerce.git ecommerce-platform
cd ecommerce-platform

# 安装依赖
npm install

# 配置环境变量
cp .env.example .env.local

# 启动数据库
docker-compose up -d

# 运行数据库迁移
npx prisma migrate dev

# 启动开发服务器
npm run dev
```

---

## 📚 教学大纲

### 第一部分：项目分析（15分钟）

1. **电商系统架构分析**
   - 微服务架构设计
   - 数据库设计模式
   - 支付流程设计

2. **技术选型分析**
   - Next.js vs React
   - PostgreSQL vs MongoDB
   - Stripe vs PayPal

3. **功能需求分析**
   - 用户端功能
   - 商家端功能
   - 管理端功能

### 第二部分：环境搭建（10分钟）

1. **开发环境配置**
   - 数据库配置
   - 支付系统配置
   - 文件存储配置

2. **Cursor配置**
   - 项目设置
   - 插件推荐
   - 调试配置

### 第三部分：数据库设计（20分钟）

1. **Prisma Schema设计**
   - 用户模型
   - 商品模型
   - 订单模型

2. **关系设计**
   - 一对多关系
   - 多对多关系
   - 数据完整性

### 第四部分：核心功能开发（30分钟）

1. **用户认证系统**
   - 注册登录
   - 权限管理
   - 会话管理

2. **商品管理系统**
   - 商品CRUD
   - 分类管理
   - 库存管理

3. **购物车系统**
   - 添加商品
   - 数量调整
   - 价格计算

### 第五部分：支付系统（15分钟）

1. **Stripe集成**
   - 支付流程
   - 订阅管理
   - 退款处理

2. **订单管理**
   - 订单创建
   - 状态跟踪
   - 物流集成

### 第六部分：管理后台（10分钟）

1. **商家后台**
   - 商品管理
   - 订单管理
   - 数据分析

2. **系统管理**
   - 用户管理
   - 系统配置
   - 日志监控

---

## 🛠️ Cursor开发技巧

### 1. 数据库Schema快速生成

**使用Cursor快速生成Prisma Schema：**

```prisma
// 使用Cmd+K生成电商系统数据库模型
// 提示词：创建电商系统的Prisma schema，包含用户、商品、订单、支付等模型

// This is your Prisma schema file,
// learn more about it in the docs: https://pris.ly/d/prisma-schema

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  username  String   @unique
  firstName String?
  lastName  String?
  phone     String?
  avatar    String?
  role      UserRole @default(CUSTOMER)
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  // 用户地址
  addresses Address[]
  // 用户订单
  orders    Order[]
  // 购物车
  cartItems CartItem[]
  // 收藏商品
  favorites Favorite[]

  @@map("users")
}

model Address {
  id       String @id @default(cuid())
  userId   String
  street   String
  city     String
  state    String
  zipCode  String
  country  String
  isDefault Boolean @default(false)
  createdAt DateTime @default(now())

  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  @@map("addresses")
}

model Category {
  id          String @id @default(cuid())
  name        String
  slug        String @unique
  description String?
  image       String?
  parentId    String?
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  // 子分类
  children Category[] @relation("CategoryHierarchy", fields: [parentId], references: [id])
  parent   Category?  @relation("CategoryHierarchy", fields: [parentId], references: [id])
  // 商品
  products Product[]

  @@map("categories")
}

model Product {
  id          String @id @default(cuid())
  name        String
  slug        String @unique
  description String
  price       Decimal
  comparePrice Decimal?
  sku         String @unique
  inventory   Int    @default(0)
  weight      Decimal?
  dimensions  String?
  images      String[]
  isActive    Boolean @default(true)
  isFeatured  Boolean @default(false)
  categoryId  String
  createdAt   DateTime @default(now())
  updatedAt   DateTime @updatedAt

  category Category @relation(fields: [categoryId], references: [id])
  variants ProductVariant[]
  reviews  Review[]
  cartItems CartItem[]
  favorites Favorite[]
  orderItems OrderItem[]

  @@map("products")
}

model ProductVariant {
  id        String @id @default(cuid())
  productId String
  name      String
  value     String
  price     Decimal?
  sku       String @unique
  inventory Int    @default(0)
  isActive  Boolean @default(true)

  product Product @relation(fields: [productId], references: [id], onDelete: Cascade)

  @@map("product_variants")
}

model Review {
  id        String @id @default(cuid())
  productId String
  userId    String
  rating    Int
  comment   String?
  createdAt DateTime @default(now())

  product Product @relation(fields: [productId], references: [id], onDelete: Cascade)

  @@map("reviews")
}

model CartItem {
  id        String @id @default(cuid())
  userId    String
  productId String
  quantity  Int
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  user    User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  product Product @relation(fields: [productId], references: [id], onDelete: Cascade)

  @@unique([userId, productId])
  @@map("cart_items")
}

model Favorite {
  id        String @id @default(cuid())
  userId    String
  productId String
  createdAt DateTime @default(now())

  user    User    @relation(fields: [userId], references: [id], onDelete: Cascade)
  product Product @relation(fields: [productId], references: [id], onDelete: Cascade)

  @@unique([userId, productId])
  @@map("favorites")
}

model Order {
  id            String @id @default(cuid())
  orderNumber   String @unique
  userId        String
  status        OrderStatus @default(PENDING)
  subtotal      Decimal
  tax           Decimal
  shipping      Decimal
  total         Decimal
  paymentStatus PaymentStatus @default(PENDING)
  paymentMethod String?
  shippingAddress Json
  billingAddress Json
  notes         String?
  createdAt     DateTime @default(now())
  updatedAt     DateTime @updatedAt

  user       User        @relation(fields: [userId], references: [id])
  orderItems OrderItem[]

  @@map("orders")
}

model OrderItem {
  id        String @id @default(cuid())
  orderId   String
  productId String
  quantity  Int
  price     Decimal
  createdAt DateTime @default(now())

  order   Order   @relation(fields: [orderId], references: [id], onDelete: Cascade)
  product Product @relation(fields: [productId], references: [id])

  @@map("order_items")
}

enum UserRole {
  CUSTOMER
  ADMIN
  SELLER
}

enum OrderStatus {
  PENDING
  PROCESSING
  SHIPPED
  DELIVERED
  CANCELLED
  REFUNDED
}

enum PaymentStatus {
  PENDING
  PAID
  FAILED
  REFUNDED
}
```

### 2. API路由快速生成

**使用Cursor快速生成Next.js API路由：**

```typescript
// 使用Cmd+K生成商品管理API
// 提示词：创建商品管理的Next.js API路由，包含CRUD操作、搜索、分页功能

import { NextApiRequest, NextApiResponse } from 'next';
import { PrismaClient } from '@prisma/client';
import { z } from 'zod';

const prisma = new PrismaClient();

// 商品创建验证schema
const createProductSchema = z.object({
  name: z.string().min(1).max(255),
  description: z.string().min(1),
  price: z.number().positive(),
  comparePrice: z.number().positive().optional(),
  sku: z.string().min(1).max(100),
  inventory: z.number().int().min(0),
  categoryId: z.string().cuid(),
  images: z.array(z.string().url()),
  isActive: z.boolean().default(true),
  isFeatured: z.boolean().default(false),
});

// 商品更新验证schema
const updateProductSchema = createProductSchema.partial();

// 获取商品列表
export default async function handler(
  req: NextApiRequest,
  res: NextApiResponse
) {
  try {
    switch (req.method) {
      case 'GET':
        return await getProducts(req, res);
      case 'POST':
        return await createProduct(req, res);
      default:
        res.setHeader('Allow', ['GET', 'POST']);
        res.status(405).json({ error: 'Method not allowed' });
    }
  } catch (error) {
    console.error('API Error:', error);
    res.status(500).json({ error: 'Internal server error' });
  }
}

// 获取商品列表
async function getProducts(req: NextApiRequest, res: NextApiResponse) {
  const {
    page = '1',
    limit = '10',
    search,
    category,
    sort = 'createdAt',
    order = 'desc',
    minPrice,
    maxPrice,
  } = req.query;

  const pageNum = parseInt(page as string);
  const limitNum = parseInt(limit as string);
  const skip = (pageNum - 1) * limitNum;

  // 构建查询条件
  const where: any = {
    isActive: true,
  };

  // 搜索条件
  if (search) {
    where.OR = [
      { name: { contains: search as string, mode: 'insensitive' } },
      { description: { contains: search as string, mode: 'insensitive' } },
      { sku: { contains: search as string, mode: 'insensitive' } },
    ];
  }

  // 分类过滤
  if (category) {
    where.categoryId = category;
  }

  // 价格过滤
  if (minPrice || maxPrice) {
    where.price = {};
    if (minPrice) where.price.gte = parseFloat(minPrice as string);
    if (maxPrice) where.price.lte = parseFloat(maxPrice as string);
  }

  // 排序条件
  const orderBy: any = {};
  orderBy[sort as string] = order;

  // 执行查询
  const [products, total] = await Promise.all([
    prisma.product.findMany({
      where,
      include: {
        category: true,
        variants: true,
        reviews: {
          select: {
            rating: true,
          },
        },
      },
      orderBy,
      skip,
      take: limitNum,
    }),
    prisma.product.count({ where }),
  ]);

  // 计算平均评分
  const productsWithRating = products.map(product => ({
    ...product,
    averageRating: product.reviews.length > 0
      ? product.reviews.reduce((sum, review) => sum + review.rating, 0) / product.reviews.length
      : 0,
    reviewCount: product.reviews.length,
  }));

  res.status(200).json({
    products: productsWithRating,
    pagination: {
      page: pageNum,
      limit: limitNum,
      total,
      pages: Math.ceil(total / limitNum),
    },
  });
}

// 创建商品
async function createProduct(req: NextApiRequest, res: NextApiResponse) {
  try {
    // 验证请求数据
    const validatedData = createProductSchema.parse(req.body);

    // 检查SKU是否已存在
    const existingProduct = await prisma.product.findUnique({
      where: { sku: validatedData.sku },
    });

    if (existingProduct) {
      return res.status(400).json({ error: 'SKU already exists' });
    }

    // 检查分类是否存在
    const category = await prisma.category.findUnique({
      where: { id: validatedData.categoryId },
    });

    if (!category) {
      return res.status(400).json({ error: 'Category not found' });
    }

    // 创建商品
    const product = await prisma.product.create({
      data: validatedData,
      include: {
        category: true,
        variants: true,
      },
    });

    res.status(201).json(product);
  } catch (error) {
    if (error instanceof z.ZodError) {
      return res.status(400).json({
        error: 'Validation error',
        details: error.errors,
      });
    }
    throw error;
  }
}
```

### 3. 组件快速生成

**使用Cursor快速生成商品组件：**

```typescript
// 使用Cmd+K生成商品卡片组件
// 提示词：创建商品卡片组件，包含图片、标题、价格、评分、添加到购物车按钮

import React, { useState } from 'react';
import Image from 'next/image';
import Link from 'next/link';
import { Heart, ShoppingCart, Star } from 'lucide-react';
import { useCartStore } from '@/store/cartStore';
import { useFavoriteStore } from '@/store/favoriteStore';

interface Product {
  id: string;
  name: string;
  slug: string;
  price: number;
  comparePrice?: number;
  images: string[];
  averageRating: number;
  reviewCount: number;
  inventory: number;
  isActive: boolean;
}

interface ProductCardProps {
  product: Product;
  className?: string;
}

export const ProductCard: React.FC<ProductCardProps> = ({ 
  product, 
  className = '' 
}) => {
  const [isLoading, setIsLoading] = useState(false);
  const [imageError, setImageError] = useState(false);
  
  const { addItem } = useCartStore();
  const { favorites, toggleFavorite } = useFavoriteStore();
  
  const isFavorite = favorites.includes(product.id);
  const isOutOfStock = product.inventory === 0;

  const handleAddToCart = async () => {
    if (isOutOfStock) return;
    
    setIsLoading(true);
    try {
      await addItem({
        productId: product.id,
        quantity: 1,
        price: product.price,
      });
    } catch (error) {
      console.error('Failed to add item to cart:', error);
    } finally {
      setIsLoading(false);
    }
  };

  const handleToggleFavorite = () => {
    toggleFavorite(product.id);
  };

  const discountPercentage = product.comparePrice 
    ? Math.round(((product.comparePrice - product.price) / product.comparePrice) * 100)
    : 0;

  return (
    <div className={`group relative bg-white rounded-lg shadow-sm hover:shadow-md transition-shadow duration-300 ${className}`}>
      {/* 图片区域 */}
      <div className="relative aspect-square overflow-hidden rounded-t-lg">
        <Link href={`/products/${product.slug}`}>
          <Image
            src={imageError ? '/placeholder-image.jpg' : product.images[0]}
            alt={product.name}
            fill
            className="object-cover group-hover:scale-105 transition-transform duration-300"
            onError={() => setImageError(true)}
          />
        </Link>
        
        {/* 折扣标签 */}
        {discountPercentage > 0 && (
          <div className="absolute top-2 left-2 bg-red-500 text-white text-xs px-2 py-1 rounded-full">
            -{discountPercentage}%
          </div>
        )}
        
        {/* 收藏按钮 */}
        <button
          onClick={handleToggleFavorite}
          className={`absolute top-2 right-2 p-2 rounded-full transition-colors ${
            isFavorite 
              ? 'bg-red-500 text-white' 
              : 'bg-white text-gray-500 hover:text-red-500'
          }`}
        >
          <Heart 
            size={16} 
            className={isFavorite ? 'fill-current' : ''} 
          />
        </button>
        
        {/* 缺货遮罩 */}
        {isOutOfStock && (
          <div className="absolute inset-0 bg-black bg-opacity-50 flex items-center justify-center">
            <span className="text-white font-medium">缺货</span>
          </div>
        )}
      </div>

      {/* 商品信息 */}
      <div className="p-4">
        <Link href={`/products/${product.slug}`}>
          <h3 className="font-medium text-gray-900 hover:text-blue-600 transition-colors line-clamp-2">
            {product.name}
          </h3>
        </Link>
        
        {/* 评分 */}
        <div className="flex items-center mt-2 space-x-1">
          <div className="flex">
            {[...Array(5)].map((_, i) => (
              <Star
                key={i}
                size={14}
                className={`${
                  i < Math.floor(product.averageRating)
                    ? 'text-yellow-400 fill-current'
                    : 'text-gray-300'
                }`}
              />
            ))}
          </div>
          <span className="text-sm text-gray-500">
            ({product.reviewCount})
          </span>
        </div>
        
        {/* 价格 */}
        <div className="flex items-center mt-2 space-x-2">
          <span className="text-lg font-semibold text-gray-900">
            ¥{product.price.toFixed(2)}
          </span>
          {product.comparePrice && (
            <span className="text-sm text-gray-500 line-through">
              ¥{product.comparePrice.toFixed(2)}
            </span>
          )}
        </div>
        
        {/* 添加到购物车按钮 */}
        <button
          onClick={handleAddToCart}
          disabled={isOutOfStock || isLoading}
          className={`w-full mt-3 flex items-center justify-center space-x-2 py-2 px-4 rounded-lg font-medium transition-colors ${
            isOutOfStock
              ? 'bg-gray-200 text-gray-500 cursor-not-allowed'
              : 'bg-blue-600 text-white hover:bg-blue-700'
          }`}
        >
          <ShoppingCart size={16} />
          <span>
            {isLoading ? '添加中...' : isOutOfStock ? '缺货' : '加入购物车'}
          </span>
        </button>
      </div>
    </div>
  );
};
```

---

## 📖 详细开发步骤

### 步骤1：项目初始化

1. **创建Next.js项目**
   ```bash
   npx create-next-app@latest ecommerce-platform --typescript --tailwind --eslint
   cd ecommerce-platform
   ```

2. **安装依赖**
   ```bash
   npm install @prisma/client prisma zustand react-query stripe @stripe/stripe-js
   npm install @headlessui/react @heroicons/react lucide-react clsx
   npm install -D @types/node
   ```

3. **配置环境变量**
   ```bash
   # .env.local
   DATABASE_URL="postgresql://username:password@localhost:5432/ecommerce"
   NEXTAUTH_SECRET="your-secret-key"
   NEXTAUTH_URL="http://localhost:3000"
   STRIPE_PUBLISHABLE_KEY="pk_test_..."
   STRIPE_SECRET_KEY="sk_test_..."
   STRIPE_WEBHOOK_SECRET="whsec_..."
   CLOUDINARY_CLOUD_NAME="your-cloud-name"
   CLOUDINARY_API_KEY="your-api-key"
   CLOUDINARY_API_SECRET="your-api-secret"
   ```

### 步骤2：数据库配置

1. **初始化Prisma**
   ```bash
   npx prisma init
   ```

2. **运行迁移**
   ```bash
   npx prisma migrate dev --name init
   npx prisma generate
   ```

3. **种子数据**
   ```bash
   npx prisma db seed
   ```

### 步骤3：状态管理配置

```typescript
// src/store/cartStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface CartItem {
  id: string;
  productId: string;
  name: string;
  price: number;
  quantity: number;
  image: string;
}

interface CartStore {
  items: CartItem[];
  total: number;
  addItem: (item: Omit<CartItem, 'id'>) => void;
  removeItem: (productId: string) => void;
  updateQuantity: (productId: string, quantity: number) => void;
  clearCart: () => void;
}

export const useCartStore = create<CartStore>()(
  persist(
    (set, get) => ({
      items: [],
      total: 0,
      
      addItem: (newItem) => {
        const items = get().items;
        const existingItem = items.find(item => item.productId === newItem.productId);
        
        if (existingItem) {
          set(state => ({
            items: state.items.map(item =>
              item.productId === newItem.productId
                ? { ...item, quantity: item.quantity + newItem.quantity }
                : item
            ),
          }));
        } else {
          set(state => ({
            items: [...state.items, { ...newItem, id: crypto.randomUUID() }],
          }));
        }
        
        // 重新计算总价
        set(state => ({
          total: state.items.reduce((sum, item) => sum + (item.price * item.quantity), 0),
        }));
      },
      
      removeItem: (productId) => {
        set(state => ({
          items: state.items.filter(item => item.productId !== productId),
        }));
        
        // 重新计算总价
        set(state => ({
          total: state.items.reduce((sum, item) => sum + (item.price * item.quantity), 0),
        }));
      },
      
      updateQuantity: (productId, quantity) => {
        if (quantity <= 0) {
          get().removeItem(productId);
          return;
        }
        
        set(state => ({
          items: state.items.map(item =>
            item.productId === productId
              ? { ...item, quantity }
              : item
          ),
        }));
        
        // 重新计算总价
        set(state => ({
          total: state.items.reduce((sum, item) => sum + (item.price * item.quantity), 0),
        }));
      },
      
      clearCart: () => {
        set({ items: [], total: 0 });
      },
    }),
    {
      name: 'cart-storage',
    }
  )
);
```

### 步骤4：支付系统集成

```typescript
// src/lib/stripe.ts
import Stripe from 'stripe';

export const stripe = new Stripe(process.env.STRIPE_SECRET_KEY!, {
  apiVersion: '2023-10-16',
});

export const createPaymentIntent = async (amount: number, currency: string = 'cny') => {
  try {
    const paymentIntent = await stripe.paymentIntents.create({
      amount: Math.round(amount * 100), // 转换为分
      currency,
      automatic_payment_methods: {
        enabled: true,
      },
    });
    
    return paymentIntent;
  } catch (error) {
    console.error('Error creating payment intent:', error);
    throw error;
  }
};

export const createCheckoutSession = async (
  items: Array<{
    price_data: {
      currency: string;
      product_data: {
        name: string;
        images: string[];
      };
      unit_amount: number;
    };
    quantity: number;
  }>,
  successUrl: string,
  cancelUrl: string
) => {
  try {
    const session = await stripe.checkout.sessions.create({
      payment_method_types: ['card'],
      line_items: items,
      mode: 'payment',
      success_url: successUrl,
      cancel_url: cancelUrl,
    });
    
    return session;
  } catch (error) {
    console.error('Error creating checkout session:', error);
    throw error;
  }
};
```

---

## 🎯 学习重点

### 1. 电商系统架构

- **微服务架构**：理解服务拆分和通信
- **数据库设计**：掌握电商数据模型设计
- **支付系统**：集成第三方支付服务
- **库存管理**：实现库存同步和扣减

### 2. 全栈开发

- **Next.js应用**：SSR、SSG、API路由
- **状态管理**：Zustand状态管理
- **数据库操作**：Prisma ORM使用
- **文件上传**：图片和文件处理

### 3. 用户体验优化

- **性能优化**：图片优化、代码分割
- **搜索功能**：商品搜索和筛选
- **购物车**：本地存储和同步
- **响应式设计**：多设备适配

---

## 📝 练习题

### 基础练习

1. **添加商品评价功能**
   - 用户评价系统
   - 评分统计
   - 评价展示

2. **添加商品推荐功能**
   - 基于浏览历史推荐
   - 相关商品推荐
   - 个性化推荐

3. **添加优惠券系统**
   - 优惠券创建和管理
   - 优惠券使用
   - 折扣计算

### 进阶练习

1. **添加库存预警功能**
   - 低库存提醒
   - 自动补货建议
   - 库存报表

2. **添加数据分析功能**
   - 销售数据统计
   - 用户行为分析
   - 商品热度分析

3. **添加多语言支持**
   - 国际化配置
   - 多语言切换
   - 本地化内容

### 高级练习

1. **添加直播带货功能**
   - 直播商品展示
   - 实时互动
   - 直播回放

2. **添加AR试穿功能**
   - AR技术集成
   - 虚拟试穿
   - 3D模型展示

3. **添加供应链管理**
   - 供应商管理
   - 采购管理
   - 物流跟踪

---

## 🚀 部署指南

### 生产环境部署

1. **数据库部署**
   ```bash
   # 使用Railway部署PostgreSQL
   # 1. 创建Railway账户
   # 2. 创建PostgreSQL服务
   # 3. 获取连接字符串
   ```

2. **应用部署**
   ```bash
   # 部署到Vercel
   npx vercel --prod
   
   # 或使用Docker部署
   docker build -t ecommerce-platform .
   docker run -p 3000:3000 ecommerce-platform
   ```

3. **域名和SSL配置**
   ```bash
   # 配置自定义域名
   # 启用SSL证书
   # 配置CDN加速
   ```

---

## 📚 参考资源

### 官方文档

- [Next.js官方文档](https://nextjs.org/docs)
- [Prisma官方文档](https://www.prisma.io/docs)
- [Stripe官方文档](https://stripe.com/docs)
- [Tailwind CSS文档](https://tailwindcss.com/docs)

### 学习资源

- [电商系统设计指南](https://www.example.com/ecommerce-design)
- [支付系统集成教程](https://www.example.com/payment-integration)
- [数据库设计最佳实践](https://www.example.com/database-design)

### 相关项目

- [Next.js E-commerce](https://github.com/example/nextjs-ecommerce)
- [Stripe Checkout](https://github.com/stripe/stripe-node)
- [Prisma Examples](https://github.com/prisma/prisma-examples)

---

**开始学习，掌握电商系统开发！** 🚀
