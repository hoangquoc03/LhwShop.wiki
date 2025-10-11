# Restful API Request Get
<h2>Cấu trúc RESTful API trong Laravel</h2>
<p>Một API RESTful trong Laravel thường gồm 3 phần chính:</p>

<table border="1" cellspacing="0" cellpadding="6">
  <thead>
    <tr>
      <th>Thành phần</th>
      <th>Vai trò</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Route (định tuyến)</td>
      <td>Xác định URL endpoint và phương thức HTTP</td>
    </tr>
    <tr>
      <td>Controller</td>
      <td>Xử lý logic (CRUD, validate, trả về JSON)</td>
    </tr>
    <tr>
      <td>Model &amp; Migration</td>
      <td>Làm việc với CSDL (ORM Eloquent)</td>
    </tr>
  </tbody>
</table>


## code 
### <?php

### namespace App\Http\Controllers\Backend;

### use App\Http\Controllers\Controller;
### use Illuminate\Http\Request;
### use App\Models\ShopSupplier;
### use App\Models\ShopProduct;
### use App\Models\ShopCategory;
### use Illuminate\Support\Facades\Validator;
### use Illuminate\Support\Facades\Storage;

### use App\Http\Requests\ShopProductDestroyRequest;
### use App\Models\ShopImportDetail;
### use App\Http\Requests\StoreProductIndexRequest;
### class ShopProductController extends Controller
### {
###     /**
###      * Display a listing of the resource.
###      */
###     public function index(StoreProductIndexRequest $request)
###     {
###         $dsShopProducts = ShopProduct::all();
###         $dsShopCategory = ShopCategory::all();
###         $dsShopSupplier = ShopSupplier::all();
###         
###         return view('backend.shop_product.index')
###         ->with('dsShopProducts',$dsShopProducts)
###         ->with('dsShopCategory',$dsShopCategory)
###         ->with('dsShopSupplier',$dsShopSupplier);
###     }
### }
### Demo
<img width="1862" height="913" alt="image" src="https://github.com/user-attachments/assets/e04e8dff-0de7-49aa-8954-dbc4cd409f78" />
