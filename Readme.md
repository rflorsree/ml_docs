# Documentación API de Notificaciones - MercadoLibre

Esta documentación describe los endpoints de notificaciones de la API de MercadoLibre organizados por categorías.

## Tabla de Contenidos

1. [Órdenes](#órdenes)
   - [Ventas](#ventas)
   - [Cancelaciones](#cancelaciones)
   - [Reclamos](#reclamos)
2. [Pagos](#pagos)
3. [Otros](#otros)
   - [Publicaciones](#publicaciones)
   - [Mensajería](#mensajería)
   - [Preguntas](#preguntas)
   - [Reputación](#reputación)

---

## Órdenes

### Ventas

#### Obtener órdenes de venta

**Endpoint:** `GET /orders/search`

**Descripción:** Obtiene las órdenes de venta asociadas a un vendedor.

**Parámetros:**
- `seller` (requerido): ID del vendedor
- `order.status`: Estado de la orden (opcional)
- `offset`: Número de resultados a omitir (default: 0)
- `limit`: Cantidad máxima de resultados (default: 50, max: 50)

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/orders/search?seller=123456789&order.status=paid'
```

**Ejemplo de respuesta:**
```json
{
  "query": "",
  "display": "complete",
  "paging": {
    "total": 1,
    "offset": 0,
    "limit": 50
  },
  "results": [
    {
      "id": 1068825849,
      "comments": null,
      "status": "paid",
      "status_detail": {
        "description": "Orden pagada",
        "code": null
      },
      "date_created": "2016-02-25T15:53:38.000-04:00",
      "date_closed": "2016-02-25T15:53:38.000-04:00",
      "last_updated": "2016-02-25T15:53:38.000-04:00",
      "order_items": [
        {
          "item": {
            "id": "MLA123456",
            "title": "Producto de ejemplo",
            "category_id": "MLA3530",
            "variation_id": null,
            "seller_sku": "SKU123"
          },
          "quantity": 1,
          "unit_price": 100.0,
          "full_unit_price": 100.0,
          "currency_id": "ARS"
        }
      ],
      "total_amount": 100.0,
      "currency_id": "ARS",
      "buyer": {
        "id": 123456789,
        "nickname": "COMPRADOR123",
        "email": "comprador@example.com",
        "first_name": "Juan",
        "last_name": "Pérez"
      },
      "seller": {
        "id": 987654321,
        "nickname": "VENDEDOR123"
      },
      "payments": [
        {
          "id": 1234567890,
          "transaction_amount": 100.0,
          "currency_id": "ARS",
          "status": "approved",
          "status_detail": "accredited",
          "date_created": "2016-02-25T15:53:38.000-04:00",
          "date_approved": "2016-02-25T15:53:38.000-04:00"
        }
      ],
      "shipping": {
        "id": 123456789,
        "shipment_type": "shipping",
        "status": "ready_to_ship",
        "date_created": "2016-02-25T15:53:38.000-04:00"
      }
    }
  ]
}
```

#### Obtener detalles de una orden

**Endpoint:** `GET /orders/{order_id}`

**Descripción:** Obtiene los detalles completos de una orden específica.

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/orders/1068825849'
```

**Ejemplo de respuesta:**
```json
{
  "id": 1068825849,
  "comments": null,
  "status": "paid",
  "status_detail": {
    "description": "Orden pagada",
    "code": null
  },
  "date_created": "2016-02-25T15:53:38.000-04:00",
  "date_closed": "2016-02-25T15:53:38.000-04:00",
  "last_updated": "2016-02-25T15:53:38.000-04:00",
  "order_items": [
    {
      "item": {
        "id": "MLA123456",
        "title": "Producto de ejemplo",
        "category_id": "MLA3530",
        "variation_id": null,
        "seller_sku": "SKU123"
      },
      "quantity": 1,
      "unit_price": 100.0,
      "full_unit_price": 100.0,
      "currency_id": "ARS"
    }
  ],
  "total_amount": 100.0,
  "currency_id": "ARS",
  "buyer": {
    "id": 123456789,
    "nickname": "COMPRADOR123",
    "email": "comprador@example.com",
    "first_name": "Juan",
    "last_name": "Pérez"
  },
  "seller": {
    "id": 987654321,
    "nickname": "VENDEDOR123"
  },
  "payments": [
    {
      "id": 1234567890,
      "transaction_amount": 100.0,
      "currency_id": "ARS",
      "status": "approved",
      "status_detail": "accredited",
      "date_created": "2016-02-25T15:53:38.000-04:00",
      "date_approved": "2016-02-25T15:53:38.000-04:00"
    }
  ],
  "shipping": {
    "id": 123456789,
    "shipment_type": "shipping",
    "status": "ready_to_ship",
    "date_created": "2016-02-25T15:53:38.000-04:00"
  }
}
```

---

### Cancelaciones

#### Obtener cancelaciones

**Endpoint:** `GET /orders/search`

**Descripción:** Obtiene las órdenes canceladas asociadas a un vendedor.

**Parámetros:**
- `seller` (requerido): ID del vendedor
- `order.status`: Estado de la orden (usar `cancelled`)

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/orders/search?seller=123456789&order.status=cancelled'
```

**Ejemplo de respuesta:**
```json
{
  "query": "",
  "display": "complete",
  "paging": {
    "total": 1,
    "offset": 0,
    "limit": 50
  },
  "results": [
    {
      "id": 1068825850,
      "comments": "Orden cancelada por el comprador",
      "status": "cancelled",
      "status_detail": {
        "description": "Orden cancelada",
        "code": "cancelled"
      },
      "date_created": "2016-02-25T15:53:38.000-04:00",
      "date_closed": "2016-02-25T16:00:00.000-04:00",
      "last_updated": "2016-02-25T16:00:00.000-04:00",
      "order_items": [
        {
          "item": {
            "id": "MLA123456",
            "title": "Producto de ejemplo",
            "category_id": "MLA3530"
          },
          "quantity": 1,
          "unit_price": 100.0,
          "full_unit_price": 100.0,
          "currency_id": "ARS"
        }
      ],
      "total_amount": 100.0,
      "currency_id": "ARS",
      "buyer": {
        "id": 123456789,
        "nickname": "COMPRADOR123"
      },
      "seller": {
        "id": 987654321,
        "nickname": "VENDEDOR123"
      },
      "cancellation": {
        "reason": "buyer",
        "cancelled_by": "buyer",
        "date_created": "2016-02-25T16:00:00.000-04:00"
      }
    }
  ]
}
```

---

### Reclamos

#### Obtener reclamos

**Endpoint:** `GET /claims/search`

**Descripción:** Obtiene los reclamos asociados a un vendedor o comprador.

**Parámetros:**
- `seller_id`: ID del vendedor (opcional)
- `buyer_id`: ID del comprador (opcional)
- `status`: Estado del reclamo (opcional)
- `offset`: Número de resultados a omitir (default: 0)
- `limit`: Cantidad máxima de resultados (default: 50, max: 50)

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/claims/search?seller_id=123456789&status=opened'
```

**Ejemplo de respuesta:**
```json
{
  "paging": {
    "total": 1,
    "offset": 0,
    "limit": 50
  },
  "results": [
    {
      "id": 1234567890,
      "order_id": 1068825849,
      "status": "opened",
      "status_detail": "claim_opened",
      "date_created": "2016-02-26T10:00:00.000-04:00",
      "date_updated": "2016-02-26T10:00:00.000-04:00",
      "claim_type": "product_not_received",
      "reason": "El producto no fue recibido",
      "claimant": {
        "id": 123456789,
        "nickname": "COMPRADOR123",
        "user_type": "buyer"
      },
      "defendant": {
        "id": 987654321,
        "nickname": "VENDEDOR123",
        "user_type": "seller"
      },
      "item": {
        "id": "MLA123456",
        "title": "Producto de ejemplo",
        "category_id": "MLA3530"
      },
      "messages": [
        {
          "id": 9876543210,
          "from": {
            "id": 123456789,
            "nickname": "COMPRADOR123"
          },
          "to": {
            "id": 987654321,
            "nickname": "VENDEDOR123"
          },
          "text": "No recibí el producto",
          "date_created": "2016-02-26T10:00:00.000-04:00",
          "status": "read"
        }
      ],
      "amount": 100.0,
      "currency_id": "ARS"
    }
  ]
}
```

#### Obtener detalles de un reclamo

**Endpoint:** `GET /claims/{claim_id}`

**Descripción:** Obtiene los detalles completos de un reclamo específico.

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/claims/1234567890'
```

**Ejemplo de respuesta:**
```json
{
  "id": 1234567890,
  "order_id": 1068825849,
  "status": "opened",
  "status_detail": "claim_opened",
  "date_created": "2016-02-26T10:00:00.000-04:00",
  "date_updated": "2016-02-26T10:00:00.000-04:00",
  "claim_type": "product_not_received",
  "reason": "El producto no fue recibido",
  "claimant": {
    "id": 123456789,
    "nickname": "COMPRADOR123",
    "user_type": "buyer"
  },
  "defendant": {
    "id": 987654321,
    "nickname": "VENDEDOR123",
    "user_type": "seller"
  },
  "item": {
    "id": "MLA123456",
    "title": "Producto de ejemplo",
    "category_id": "MLA3530"
  },
  "messages": [
    {
      "id": 9876543210,
      "from": {
        "id": 123456789,
        "nickname": "COMPRADOR123"
      },
      "to": {
        "id": 987654321,
        "nickname": "VENDEDOR123"
      },
      "text": "No recibí el producto",
      "date_created": "2016-02-26T10:00:00.000-04:00",
      "status": "read"
    }
  ],
  "amount": 100.0,
  "currency_id": "ARS"
}
```

---

## Pagos

### Obtener información de pagos

**Endpoint:** `GET /payments/{payment_id}`

**Descripción:** Obtiene los detalles de un pago específico realizado a través de Mercado Pago.

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/payments/1234567890'
```

**Ejemplo de respuesta:**
```json
{
  "id": 1234567890,
  "transaction_amount": 100.0,
  "currency_id": "ARS",
  "status": "approved",
  "status_detail": "accredited",
  "operation_type": "regular_payment",
  "date_created": "2016-02-25T15:53:38.000-04:00",
  "date_approved": "2016-02-25T15:53:38.000-04:00",
  "date_last_updated": "2016-02-25T15:53:38.000-04:00",
  "money_release_date": "2016-02-27T15:53:38.000-04:00",
  "payment_method_id": "visa",
  "payment_type_id": "credit_card",
  "collector": {
    "id": 987654321,
    "nickname": "VENDEDOR123"
  },
  "payer": {
    "id": 123456789,
    "email": "comprador@example.com",
    "identification": {
      "type": "DNI",
      "number": "12345678"
    }
  },
  "order": {
    "id": 1068825849,
    "type": "mercadolibre"
  },
  "external_reference": "REF123456",
  "description": "Pago de orden #1068825849",
  "fee_details": [
    {
      "type": "mercadopago_fee",
      "amount": 4.9,
      "fee_payer": "collector"
    }
  ],
  "net_amount": 95.1
}
```

### Buscar pagos

**Endpoint:** `GET /payments/search`

**Descripción:** Busca pagos según criterios específicos.

**Parámetros:**
- `collector_id`: ID del vendedor (opcional)
- `payer_id`: ID del comprador (opcional)
- `status`: Estado del pago (opcional)
- `external_reference`: Referencia externa (opcional)
- `offset`: Número de resultados a omitir (default: 0)
- `limit`: Cantidad máxima de resultados (default: 50, max: 50)

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/payments/search?collector_id=987654321&status=approved'
```

**Ejemplo de respuesta:**
```json
{
  "paging": {
    "total": 1,
    "offset": 0,
    "limit": 50
  },
  "results": [
    {
      "id": 1234567890,
      "transaction_amount": 100.0,
      "currency_id": "ARS",
      "status": "approved",
      "status_detail": "accredited",
      "operation_type": "regular_payment",
      "date_created": "2016-02-25T15:53:38.000-04:00",
      "date_approved": "2016-02-25T15:53:38.000-04:00",
      "payment_method_id": "visa",
      "payment_type_id": "credit_card",
      "collector": {
        "id": 987654321,
        "nickname": "VENDEDOR123"
      },
      "payer": {
        "id": 123456789,
        "email": "comprador@example.com"
      },
      "order": {
        "id": 1068825849,
        "type": "mercadolibre"
      }
    }
  ]
}
```

---

## Otros

### Publicaciones

#### Obtener publicaciones del vendedor

**Endpoint:** `GET /users/{user_id}/items/search`

**Descripción:** Obtiene las publicaciones de un vendedor específico.

**Parámetros:**
- `status`: Estado de la publicación (active, paused, closed, etc.)
- `offset`: Número de resultados a omitir (default: 0)
- `limit`: Cantidad máxima de resultados (default: 50, max: 50)

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/users/987654321/items/search?status=active'
```

**Ejemplo de respuesta:**
```json
{
  "paging": {
    "total": 1,
    "offset": 0,
    "limit": 50
  },
  "results": [
    {
      "id": "MLA123456",
      "title": "Producto de ejemplo",
      "category_id": "MLA3530",
      "price": 100.0,
      "currency_id": "ARS",
      "available_quantity": 10,
      "sold_quantity": 5,
      "status": "active",
      "listing_type_id": "gold_special",
      "condition": "new",
      "permalink": "https://articulo.mercadolibre.com.ar/MLA-123456",
      "thumbnail": "http://http2.mlstatic.com/D_123456-MLA123456.jpg",
      "pictures": [
        {
          "id": "123456-MLA123456_1",
          "url": "http://http2.mlstatic.com/D_123456-MLA123456.jpg"
        }
      ],
      "date_created": "2016-02-20T10:00:00.000-04:00",
      "last_updated": "2016-02-25T15:00:00.000-04:00"
    }
  ]
}
```

#### Obtener detalles de una publicación

**Endpoint:** `GET /items/{item_id}`

**Descripción:** Obtiene los detalles completos de una publicación específica.

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/items/MLA123456'
```

**Ejemplo de respuesta:**
```json
{
  "id": "MLA123456",
  "site_id": "MLA",
  "title": "Producto de ejemplo",
  "subtitle": null,
  "seller_id": 987654321,
  "category_id": "MLA3530",
  "official_store_id": null,
  "price": 100.0,
  "base_price": 100.0,
  "original_price": null,
  "currency_id": "ARS",
  "initial_quantity": 10,
  "available_quantity": 10,
  "sold_quantity": 5,
  "sale_terms": [],
  "buying_mode": "buy_it_now",
  "listing_type_id": "gold_special",
  "start_time": "2016-02-20T10:00:00.000-04:00",
  "stop_time": "2026-02-20T10:00:00.000-04:00",
  "condition": "new",
  "permalink": "https://articulo.mercadolibre.com.ar/MLA-123456",
  "thumbnail": "http://http2.mlstatic.com/D_123456-MLA123456.jpg",
  "pictures": [
    {
      "id": "123456-MLA123456_1",
      "url": "http://http2.mlstatic.com/D_123456-MLA123456.jpg",
      "secure_url": "https://http2.mlstatic.com/D_123456-MLA123456.jpg"
    }
  ],
  "video_id": null,
  "descriptions": [
    {
      "id": "MLA123456-1234567890123456"
    }
  ],
  "accepts_mercadopago": true,
  "non_mercado_pago_payment_methods": [],
  "shipping": {
    "mode": "me2",
    "free_shipping": false,
    "tags": [],
    "logistic_type": "xd_drop_off",
    "store_pick_up": false
  },
  "international_delivery_mode": "none",
  "seller_address": {
    "city": {
      "name": "Buenos Aires"
    },
    "state": {
      "name": "Capital Federal"
    },
    "country": {
      "id": "AR",
      "name": "Argentina"
    }
  },
  "seller_contact": null,
  "location": {},
  "coverage_areas": [],
  "attributes": [],
  "warnings": [],
  "listing_source": "",
  "variations": [],
  "status": "active",
  "sub_status": [],
  "tags": [],
  "warranty": null,
  "catalog_product_id": null,
  "domain_id": "MLA-CELLPHONES",
  "parent_item_id": null,
  "differential_pricing": null,
  "deal_ids": [],
  "automatic_relist": false,
  "date_created": "2016-02-20T10:00:00.000-04:00",
  "last_updated": "2016-02-25T15:00:00.000-04:00",
  "health": null,
  "catalog_listing": false
}
```

---

### Mensajería

#### Obtener mensajes de una orden

**Endpoint:** `GET /messages/orders/{order_id}`

**Descripción:** Obtiene los mensajes asociados a una orden específica.

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/messages/orders/1068825849'
```

**Ejemplo de respuesta:**
```json
{
  "order_id": 1068825849,
  "messages": [
    {
      "id": 9876543210,
      "from": {
        "id": 123456789,
        "nickname": "COMPRADOR123",
        "user_type": "buyer"
      },
      "to": {
        "id": 987654321,
        "nickname": "VENDEDOR123",
        "user_type": "seller"
      },
      "text": "¿Cuándo llegará el producto?",
      "date_created": "2016-02-26T10:00:00.000-04:00",
      "date_read": "2016-02-26T10:05:00.000-04:00",
      "status": "read",
      "attachments": []
    },
    {
      "id": 9876543211,
      "from": {
        "id": 987654321,
        "nickname": "VENDEDOR123",
        "user_type": "seller"
      },
      "to": {
        "id": 123456789,
        "nickname": "COMPRADOR123",
        "user_type": "buyer"
      },
      "text": "El producto llegará en 3 días hábiles",
      "date_created": "2016-02-26T10:10:00.000-04:00",
      "date_read": "2016-02-26T10:15:00.000-04:00",
      "status": "read",
      "attachments": []
    }
  ],
  "paging": {
    "total": 2,
    "offset": 0,
    "limit": 50
  }
}
```

#### Enviar mensaje

**Endpoint:** `POST /messages/orders/{order_id}`

**Descripción:** Envía un mensaje relacionado con una orden.

**Ejemplo de solicitud:**
```bash
curl -X POST \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  -H 'Content-Type: application/json' \
  -d '{
    "text": "Gracias por tu compra. El producto será enviado mañana."
  }' \
  'https://api.mercadolibre.com/messages/orders/1068825849'
```

**Ejemplo de respuesta:**
```json
{
  "id": 9876543212,
  "from": {
    "id": 987654321,
    "nickname": "VENDEDOR123",
    "user_type": "seller"
  },
  "to": {
    "id": 123456789,
    "nickname": "COMPRADOR123",
    "user_type": "buyer"
  },
  "text": "Gracias por tu compra. El producto será enviado mañana.",
  "date_created": "2016-02-26T11:00:00.000-04:00",
  "status": "unread",
  "attachments": []
}
```

---

### Preguntas

#### Obtener preguntas de un ítem

**Endpoint:** `GET /questions/search`

**Descripción:** Obtiene las preguntas realizadas sobre un ítem específico.

**Parámetros:**
- `item_id`: ID del ítem (requerido)
- `status`: Estado de la pregunta (UNANSWERED, ANSWERED, CLOSED_UNANSWERED)
- `offset`: Número de resultados a omitir (default: 0)
- `limit`: Cantidad máxima de resultados (default: 50, max: 50)

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/questions/search?item_id=MLA123456&status=UNANSWERED'
```

**Ejemplo de respuesta:**
```json
{
  "total": 1,
  "questions": [
    {
      "id": 3957150025,
      "date_created": "2016-02-26T10:00:00.000-04:00",
      "item_id": "MLA123456",
      "status": "UNANSWERED",
      "text": "¿Este producto tiene garantía?",
      "from": {
        "id": 123456789,
        "answered_questions": 0
      },
      "answer": null
    }
  ]
}
```

#### Responder una pregunta

**Endpoint:** `POST /answers`

**Descripción:** Responde a una pregunta realizada por un comprador.

**Ejemplo de solicitud:**
```bash
curl -X POST \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  -H 'Content-Type: application/json' \
  -d '{
    "question_id": 3957150025,
    "text": "Sí, el producto tiene garantía de 12 meses."
  }' \
  'https://api.mercadolibre.com/answers'
```

**Ejemplo de respuesta:**
```json
{
  "id": 123456789,
  "question_id": 3957150025,
  "text": "Sí, el producto tiene garantía de 12 meses.",
  "status": "ACTIVE",
  "date_created": "2016-02-26T11:00:00.000-04:00",
  "date_updated": "2016-02-26T11:00:00.000-04:00"
}
```

#### Obtener tiempo de respuesta a preguntas

**Endpoint:** `GET /users/{user_id}/questions/response_time`

**Descripción:** Calcula el tiempo promedio que un vendedor tarda en responder las preguntas de los compradores.

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/users/987654321/questions/response_time'
```

**Ejemplo de respuesta:**
```json
{
  "user_id": 987654321,
  "total": {
    "response_time": 22
  },
  "weekend": {
    "response_time": 8,
    "sales_percent_increase": null
  },
  "weekdays_working_hours": {
    "response_time": 8,
    "sales_percent_increase": null
  },
  "weekdays_extra_hours": {
    "response_time": 72,
    "sales_percent_increase": 10
  }
}
```

---

### Reputación

#### Obtener reputación del vendedor

**Endpoint:** `GET /users/{user_id}/reputation`

**Descripción:** Obtiene la reputación y métricas de un vendedor.

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/users/987654321/reputation'
```

**Ejemplo de respuesta:**
```json
{
  "user_id": 987654321,
  "level_id": "5_green",
  "power_seller_status": "platinum",
  "transactions": {
    "period": "historic",
    "total": 150,
    "completed": 145,
    "canceled": 5,
    "ratings": {
      "positive": 140,
      "neutral": 3,
      "negative": 2
    },
    "reviews": {
      "total": 145,
      "paid": 145,
      "free": 0
    }
  },
  "metrics": {
    "sales": {
      "period": "60 days",
      "completed": 50
    },
    "claims": {
      "period": "60 days",
      "rate": 0.02,
      "value": 1,
      "excluded": {
        "rate": 0,
        "value": 0
      }
    },
    "delayed_handling_time": {
      "period": "60 days",
      "rate": 0.05,
      "value": 2,
      "excluded": {
        "rate": 0,
        "value": 0
      }
    },
    "cancellations": {
      "period": "60 days",
      "rate": 0.03,
      "value": 1,
      "excluded": {
        "rate": 0,
        "value": 0
      }
    }
  }
}
```

#### Obtener calificaciones del vendedor

**Endpoint:** `GET /reviews/item/{item_id}`

**Descripción:** Obtiene las calificaciones y reseñas de un ítem específico.

**Ejemplo de solicitud:**
```bash
curl -X GET \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  'https://api.mercadolibre.com/reviews/item/MLA123456'
```

**Ejemplo de respuesta:**
```json
{
  "item_id": "MLA123456",
  "rating_levels": {
    "one_star": 0,
    "two_star": 0,
    "three_star": 1,
    "four_star": 2,
    "five_star": 12
  },
  "reviews": [
    {
      "id": 1234567890,
      "date_created": "2016-02-20T10:00:00.000-04:00",
      "status": "published",
      "title": "Excelente producto",
      "content": "El producto llegó en perfecto estado y antes de lo esperado.",
      "rating": 5,
      "likes": 3,
      "dislikes": 0,
      "reviewer": {
        "id": 123456789,
        "nickname": "COMPRADOR123"
      },
      "pictures": []
    },
    {
      "id": 1234567891,
      "date_created": "2016-02-21T10:00:00.000-04:00",
      "status": "published",
      "title": "Buen producto",
      "content": "Cumple con las expectativas.",
      "rating": 4,
      "likes": 1,
      "dislikes": 0,
      "reviewer": {
        "id": 987654321,
        "nickname": "COMPRADOR456"
      },
      "pictures": []
    }
  ],
  "paging": {
    "total": 15,
    "offset": 0,
    "limit": 50
  }
}
```

---

## Webhooks y Notificaciones

### Configurar webhook

**Endpoint:** `POST /users/{user_id}/applications/{application_id}/webhooks`

**Descripción:** Configura un webhook para recibir notificaciones de eventos.

**Ejemplo de solicitud:**
```bash
curl -X POST \
  -H 'Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567' \
  -H 'Content-Type: application/json' \
  -d '{
    "url": "https://tu-dominio.com/webhooks/mercadolibre",
    "topics": [
      "orders",
      "payments",
      "items",
      "questions",
      "messages",
      "claims"
    ]
  }' \
  'https://api.mercadolibre.com/users/987654321/applications/123456789/webhooks'
```

**Ejemplo de respuesta:**
```json
{
  "id": 1234567890,
  "user_id": 987654321,
  "application_id": 123456789,
  "url": "https://tu-dominio.com/webhooks/mercadolibre",
  "topics": [
    "orders",
    "payments",
    "items",
    "questions",
    "messages",
    "claims"
  ],
  "status": "active",
  "date_created": "2016-02-20T10:00:00.000-04:00",
  "date_updated": "2016-02-20T10:00:00.000-04:00"
}
```

### Ejemplo de payload de webhook

Cuando ocurre un evento, MercadoLibre envía una notificación POST a la URL configurada con el siguiente formato:

**Ejemplo de notificación de orden:**
```json
{
  "_id": "1234567890",
  "resource": "/orders/1068825849",
  "user_id": 987654321,
  "topic": "orders",
  "application_id": 123456789,
  "attempts": 1,
  "sent": "2016-02-25T15:53:38.000-04:00",
  "received": "2016-02-25T15:53:38.000-04:00"
}
```

**Ejemplo de notificación de pago:**
```json
{
  "_id": "1234567891",
  "resource": "/payments/1234567890",
  "user_id": 987654321,
  "topic": "payments",
  "application_id": 123456789,
  "attempts": 1,
  "sent": "2016-02-25T15:53:38.000-04:00",
  "received": "2016-02-25T15:53:38.000-04:00"
}
```

**Ejemplo de notificación de pregunta:**
```json
{
  "_id": "1234567892",
  "resource": "/questions/3957150025",
  "user_id": 987654321,
  "topic": "questions",
  "application_id": 123456789,
  "attempts": 1,
  "sent": "2016-02-26T10:00:00.000-04:00",
  "received": "2016-02-26T10:00:00.000-04:00"
}
```

---

## Autenticación

Todos los endpoints requieren autenticación mediante OAuth 2.0. Incluye el token de acceso en el header `Authorization`:

```
Authorization: Bearer APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567
```

### Obtener Access Token

**Endpoint:** `POST /oauth/token`

**Ejemplo de solicitud:**
```bash
curl -X POST \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d 'grant_type=authorization_code' \
  -d 'client_id=TU_CLIENT_ID' \
  -d 'client_secret=TU_CLIENT_SECRET' \
  -d 'code=CODIGO_AUTORIZACION' \
  -d 'redirect_uri=TU_REDIRECT_URI' \
  'https://api.mercadolibre.com/oauth/token'
```

**Ejemplo de respuesta:**
```json
{
  "access_token": "APP_USR-123456-090515-8cc4448aac10d5105474e1351-1234567",
  "token_type": "bearer",
  "expires_in": 21600,
  "scope": "offline_access read write",
  "user_id": 987654321,
  "refresh_token": "TG-5b9032b4e23464aed1f959f-1234567"
}
```

---

## Códigos de Estado HTTP

- `200 OK`: Solicitud exitosa
- `201 Created`: Recurso creado exitosamente
- `400 Bad Request`: Solicitud inválida
- `401 Unauthorized`: Token de acceso inválido o expirado
- `403 Forbidden`: No tienes permisos para acceder al recurso
- `404 Not Found`: Recurso no encontrado
- `429 Too Many Requests`: Límite de solicitudes excedido
- `500 Internal Server Error`: Error interno del servidor

---

## Límites de Rate

MercadoLibre aplica límites de rate limiting:
- **Límite general**: 10,000 solicitudes por hora por aplicación
- **Límite por usuario**: 1,000 solicitudes por hora por usuario

Si excedes estos límites, recibirás un error `429 Too Many Requests`.

---

## Referencias

- [Documentación oficial de la API de MercadoLibre](https://developers.mercadolibre.com.ar/es_ar/api-docs-es)
- [Documentación de Mercado Pago](https://www.mercadopago.com.ar/developers/es/docs)
- [Guía de autenticación OAuth 2.0](https://developers.mercadolibre.com.ar/es_ar/autenticacion-y-autorizacion)

