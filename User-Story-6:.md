
## Database model:
 (mô hình cơ sở dữ liệu) là cách tổ chức, cấu trúc và định nghĩa dữ liệu trong hệ quản trị cơ sở dữ liệu (DBMS). Nó xác định:

Dữ liệu được lưu thế nào (dạng bảng, document, graph, key-value...).

Quan hệ giữa dữ liệu (khóa ngoại, liên kết, tham chiếu...).

Ràng buộc (toàn vẹn dữ liệu, unique, not null...).

## Các loại mô hình phổ biến:

Mô hình quan hệ (Relational Model)

Dữ liệu tổ chức dưới dạng bảng (table) gồm hàng (row) và cột (column).

Ví dụ: MySQL, PostgreSQL, SQL Server.

Mô hình hướng đối tượng (Object-oriented Model)

Lưu dữ liệu như đối tượng với thuộc tính + phương thức.

Ví dụ: db4o, ObjectDB.

Mô hình NoSQL

Document-based (MongoDB)

Key-Value (Redis)

Column-based (Cassandra)

Graph-based (Neo4j)

Mô hình đa mô hình (Multi-model)

Kết hợp nhiều cách lưu trữ: ví dụ ArangoDB (vừa document vừa graph).
## Code Model:
### namespace App\Models;

### use Illuminate\Foundation\Auth\User as Authenticatable;
### use App\Models\ShopOrder;
### use App\Models\ShopProductReview;
### use App\Models\ShopCustomerVoucher;

### class ShopCustomer extends Authenticatable
### {
###     protected $table = 'shop_customers';
###     protected $fillable = [
###         'username',
###         'last_name',
###         'first_name',
###         'gender',
###         'email',
###         'birthday',
###         'avatar',
###         'code',
###         'company',
###         'phone',
###         'billing_address',
###         'shipping_address',
###         'city',
###         'state',
###         'postal_code',
###         'country',
###         'remember_token',
###         'activate_code',
###         'status',
###         'created_at',
###         'updated_at',
###         'password'
###     ];

###     protected $hidden = [
###         'password', 'remember_token'
###     ];

###     protected $dates = [
###         'birthday',
###         'created_at',
###         'updated_at'
###     ];

###     protected $dateFormat = 'Y-m-d H:i:s';
### }
## Nhận xét:

<img width="1175" height="891" alt="image" src="https://github.com/user-attachments/assets/93ee7724-c56c-4283-9db5-274c7d6933e8" />

