# Restful API Request Get
<html>
<body>
<!--StartFragment--><h2 data-start="227" data-end="270"> Cấu trúc RESTful API trong Laravel</h2>
<p data-start="272" data-end="326">Một API RESTful trong Laravel thường gồm 3 phần chính:</p>
<div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Thành phần | Vai trò
-- | --
Route (định tuyến) | Xác định URL endpoint và phương thức HTTP
Controller | Xử lý logic (CRUD, validate, trả về JSON)
Model & Migration | Làm việc với CSDL (ORM Eloquent)

</div></div><!--EndFragment-->
</body>
</html>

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
