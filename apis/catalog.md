# API — Catalog & Sản phẩm

Catalog là tính năng quản lý danh mục sản phẩm của tài khoản Zalo Business.

## Catalog

### createCatalog
```typescript
api.createCatalog(catalogName: string): Promise<{
    item: CatalogItem;
    version_ls_catalog: number;
    version_catalog: number;
}>
// CatalogItem: { id, name, version, ownerId, isDefault, path, catalogPhoto, totalProduct, created_time }
```

### updateCatalog
```typescript
api.updateCatalog(payload: {
    catalogId: string;
    catalogName: string;
}): Promise<{ item: CatalogItem; version_ls_catalog, version_catalog }>
```

### deleteCatalog
```typescript
api.deleteCatalog(catalogId: string): Promise<"">
```

### getCatalogList
```typescript
api.getCatalogList(): Promise<...>
```

---

## Sản phẩm

### createProductCatalog
```typescript
api.createProductCatalog(payload: {
    catalogId: string;
    productName: string;
    price: string;
    description: string;
    files?: AttachmentSource[];     // tối đa 5 ảnh — bỏ qua nếu có product_photos
    product_photos?: string[];      // URLs từ uploadProductPhoto, tối đa 5
}): Promise<{
    item: ProductCatalogItem;
    version_ls_catalog: number;
    version_catalog: number;
}>
```
```typescript
// Tạo sản phẩm với ảnh từ file
await api.createProductCatalog({
    catalogId: "catalog_id_here",
    productName: "Áo thun cổ tròn",
    price: "150000",
    description: "Chất liệu cotton 100%, thoáng mát",
    files: ["./product1.jpg", "./product2.jpg"],
});

// Tạo sản phẩm với URL ảnh (upload trước)
const photo = await api.uploadProductPhoto({ file: "./product.jpg" });
await api.createProductCatalog({
    catalogId: "catalog_id_here",
    productName: "Áo khoác",
    price: "350000",
    description: "...",
    product_photos: [photo.normalUrl],
});
```

### updateProductCatalog
```typescript
api.updateProductCatalog(payload: {
    catalogId: string;
    productId: string;
    productName: string;
    price: string;
    description: string;
    createTime: number;
    files?: AttachmentSource[];
    product_photos?: string[];
}): Promise<{ item: ProductCatalogItem; version_ls_catalog, version_catalog }>
```

### deleteProductCatalog
```typescript
api.deleteProductCatalog(payload: {
    productIds: string | string[];
    catalogId: string;
}): Promise<{
    item: number[];
    version_ls_catalog: number;
    version_catalog: number;
}>
```

### getProductCatalogList
```typescript
api.getProductCatalogList(payload: {
    catalogId: string;
    limit?: number;          // default: 100
    versionCatalog?: number;
    lastProductId?: string;
    page?: number;           // default: 0
}): Promise<{
    items: ProductCatalogItem[];
    version: number;
    has_more: number;
}>
// ProductCatalogItem: { product_id, product_name, price, description,
//   product_photos: string[], catalog_id, owner_id, create_time, path, currency_unit }
```

### uploadProductPhoto
Upload ảnh sản phẩm, lấy URL để dùng trong createProductCatalog.
```typescript
api.uploadProductPhoto(payload: { file: AttachmentSource }): Promise<{
    normalUrl: string;
    photoId: string;
    hdUrl: string;
    thumbUrl: string;
    finished: number;
    clientFileId: number;
    chunkId: number;
}>
```
