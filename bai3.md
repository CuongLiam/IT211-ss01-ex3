# Bài 3 - Tối ưu và Kiểm soát API Quản lý Kho hàng

## Phần 1 - Phân tích logic

### 1. Vai trò của HTTP Status Codes trong RESTful API

HTTP Status Codes giúp client hiểu chính xác kết quả xử lý của server sau mỗi request.

Một REST API mạnh và dễ tích hợp phải luôn trả về:

* Mã trạng thái HTTP phù hợp.
* Dữ liệu phản hồi rõ ràng.
* Phân biệt được thành công và lỗi.

Ví dụ:

| Status Code               | Ý nghĩa                                 |
| ------------------------- | --------------------------------------- |
| 200 OK                    | Request thành công                      |
| 201 CREATED               | Tạo dữ liệu thành công                  |
| 204 NO CONTENT            | Xóa thành công, không có dữ liệu trả về |
| 404 NOT FOUND             | Không tìm thấy tài nguyên               |
| 400 BAD REQUEST           | Request không hợp lệ                    |
| 500 INTERNAL SERVER ERROR | Lỗi phía server                         |

---

### 2. Tại sao trả về null gây khó khăn cho client?

Ví dụ sai:

```java id="7v9k2c"
@GetMapping("/{id}")
public Item getItemById(@PathVariable Long id) {
    return null;
}
```

Khi server trả về `null`:

* Client không biết item không tồn tại hay server bị lỗi.
* Có thể vẫn nhận HTTP 200 OK.
* Frontend khó xử lý logic hiển thị lỗi.
* Dễ phát sinh NullPointerException.

Ví dụ response không chuẩn:

```json id="p1l8mf"
null
```

hoặc:

```json id="e7y9qw"
{}
```

Client sẽ không biết đây là:

* dữ liệu rỗng,
* lỗi server,
* hay item không tồn tại.

---

### 3. Tại sao nên dùng ResponseEntity với HttpStatus.NOT_FOUND?

Ví dụ đúng:

```java id="j8c3nv"
return new ResponseEntity<>(HttpStatus.NOT_FOUND);
```

Server sẽ trả về:

```text id="y1w7pa"
HTTP 404 NOT FOUND
```

Client dễ dàng xử lý:

```javascript id="cw7m2l"
if(response.status === 404){
    showError("Không tìm thấy sản phẩm");
}
```

Điều này giúp:

* API rõ ràng hơn.
* Client dễ xử lý lỗi.
* Tuân thủ chuẩn RESTful.

---

### 4. Content Negotiation là gì?

Content Negotiation cho phép client lựa chọn định dạng dữ liệu mong muốn thông qua header `Accept`.

Ví dụ:

```http id="j1k8sv"
Accept: application/json
```

hoặc:

```http id="k9x7tp"
Accept: application/xml
```

Server sẽ trả về đúng định dạng tương ứng.

---

### 5. Tại sao cần Jackson Dataformat XML?

Spring Boot mặc định hỗ trợ JSON thông qua Jackson.

Để hỗ trợ XML, cần thêm dependency:

```xml id="x7m4zh"
<dependency>
    <groupId>com.fasterxml.jackson.dataformat</groupId>
    <artifactId>jackson-dataformat-xml</artifactId>
</dependency>
```

Dependency này giúp:

* Chuyển object Java sang XML.
* Hỗ trợ Content Negotiation với XML.
* Tự động serialize/deserialize dữ liệu XML.

Nếu không có dependency này:

* Request XML sẽ lỗi.
* API chỉ trả về JSON.

---

## Phần 2 - Thực thi

## 1. Dependency hỗ trợ XML

### Maven

```xml id="b7s2qe"
<dependency>
    <groupId>com.fasterxml.jackson.dataformat</groupId>
    <artifactId>jackson-dataformat-xml</artifactId>
</dependency>
```

---

## 2. Model Item

```java id="f2m9rk"
import com.fasterxml.jackson.dataformat.xml.annotation.JacksonXmlRootElement;

@JacksonXmlRootElement(localName = "item")
public class Item {

    private Long id;

    private String name;

    private int quantity;

    public Item() {
    }

    public Item(Long id, String name, int quantity) {
        this.id = id;
        this.name = name;
        this.quantity = quantity;
    }

    public Long getId() {
        return id;
    }

    public void setId(Long id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public int getQuantity() {
        return quantity;
    }

    public void setQuantity(int quantity) {
        this.quantity = quantity;
    }
}
```

---

## 3. ItemController

```java id="q4n8zb"
import org.springframework.http.HttpStatus;
import org.springframework.http.MediaType;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.util.concurrent.atomic.AtomicLong;

@RestController
@RequestMapping("/api/v1/items")
public class ItemController {

    private List<Item> items = new ArrayList<>();

    private AtomicLong nextId = new AtomicLong(1);

    // GET Item theo ID
    @GetMapping(
            value = "/{id}",
            produces = {
                    MediaType.APPLICATION_JSON_VALUE,
                    MediaType.APPLICATION_XML_VALUE
            }
    )
    public ResponseEntity<Item> getItemById(@PathVariable Long id) {

        Optional<Item> existingItem = items.stream()
                .filter(i -> i.getId().equals(id))
                .findFirst();

        if (existingItem.isPresent()) {
            return new ResponseEntity<>(existingItem.get(), HttpStatus.OK);
        }

        return new ResponseEntity<>(HttpStatus.NOT_FOUND);
    }

    // POST tạo mới Item
    @PostMapping(
            produces = {
                    MediaType.APPLICATION_JSON_VALUE,
                    MediaType.APPLICATION_XML_VALUE
            }
    )
    public ResponseEntity<Item> createItem(@RequestBody Item item) {

        item.setId(nextId.getAndIncrement());

        items.add(item);

        return new ResponseEntity<>(item, HttpStatus.CREATED);
    }

    // PUT cập nhật Item
    @PutMapping(
            value = "/{id}",
            produces = {
                    MediaType.APPLICATION_JSON_VALUE,
                    MediaType.APPLICATION_XML_VALUE
            }
    )
    public ResponseEntity<Item> updateItem(
            @PathVariable Long id,
            @RequestBody Item item
    ) {

        Optional<Item> existingItem = items.stream()
                .filter(i -> i.getId().equals(id))
                .findFirst();

        if (existingItem.isPresent()) {

            Item updatedItem = existingItem.get();

            updatedItem.setName(item.getName());

            updatedItem.setQuantity(item.getQuantity());

            return new ResponseEntity<>(updatedItem, HttpStatus.OK);
        }

        return new ResponseEntity<>(HttpStatus.NOT_FOUND);
    }

    // DELETE Item
    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteItem(@PathVariable Long id) {

        Optional<Item> existingItem = items.stream()
                .filter(i -> i.getId().equals(id))
                .findFirst();

        if (existingItem.isPresent()) {

            items.remove(existingItem.get());

            return new ResponseEntity<>(HttpStatus.NO_CONTENT);
        }

        return new ResponseEntity<>(HttpStatus.NOT_FOUND);
    }
}
```

---

# 4. Kiểm thử bằng Postman

---

## GET Item tồn tại

Request:

```http id="v8t0am"
GET /api/v1/items/1
Accept: application/json
```

Response:

```json id="k1z8wh"
{
  "id": 1,
  "name": "Milk",
  "quantity": 50
}
```

Status:

```text id="z7u9qe"
200 OK
```

---

## GET Item không tồn tại

Request:

```http id="r5x1on"
GET /api/v1/items/99
```

Response:

```text id="m4k8dp"
404 NOT FOUND
```

---

## POST tạo mới Item

Request:

```http id="a2t8mf"
POST /api/v1/items
Content-Type: application/json
```

Body:

```json id="u1m6qe"
{
  "name": "Bread",
  "quantity": 20
}
```

Response:

```json id="p9z5kt"
{
  "id": 1,
  "name": "Bread",
  "quantity": 20
}
```

Status:

```text id="s6v8wr"
201 CREATED
```

---

## PUT cập nhật Item

Request:

```http id="c8n4yx"
PUT /api/v1/items/1
```

Body:

```json id="g3w9kf"
{
  "name": "Updated Bread",
  "quantity": 30
}
```

Response:

```json id="d0m1zc"
{
  "id": 1,
  "name": "Updated Bread",
  "quantity": 30
}
```

Status:

```text id="x9t5rv"
200 OK
```

---

## DELETE Item

Request:

```http id="b7f1qs"
DELETE /api/v1/items/1
```

Response:

```text id="w8k3nm"
204 NO CONTENT
```

---

## Kiểm thử XML

Request:

```http id="k5r7we"
GET /api/v1/items/1
Accept: application/xml
```

Response XML:

```xml id="r9t2mu"
<item>
    <id>1</id>
    <name>Bread</name>
    <quantity>20</quantity>
</item>
```

---

# Kết luận

API sau khi tối ưu đã:

* Trả về đúng HTTP Status Codes.
* Hỗ trợ xử lý lỗi chuẩn RESTful.
* Hỗ trợ cả JSON và XML.
* Dễ tích hợp với frontend và hệ thống cũ.
* Giúp client xử lý lỗi rõ ràng và chính xác hơn.
