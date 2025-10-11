# Request API request post
<html>
<body>
<!--StartFragment--><div class="_tableContainer_1rjym_1"><div tabindex="-1" class="group _tableWrapper_1rjym_13 flex w-fit flex-col-reverse">
Thành phần | Mô tả
-- | --
Phương thức (Method) | POST
Mục đích | Gửi dữ liệu mới lên server để tạo mới bản ghi
URL ví dụ | /api/products
Body (payload) | Dữ liệu JSON hoặc form data (ví dụ: tên sản phẩm, giá, ảnh, ...)

</div></div>
<!--EndFragment-->
</body>
</html>
## code
### public function store(Request $request)
###     {
###         $validator = Validator::make($request->all(), [
###             'product_name'        => 'required|min:3|max:100',
###             'standard_cost'       => 'required|min:3|max:17',
###             'list_price'          => 'required|min:3|max:17',
###             'quantity_per_unit'   => 'required|min:1|max:17',
###             'discontinued'        => 'required|boolean',
###             'is_featured'         => 'required|boolean',
###             'is_new'              => 'required|boolean',
###             'short_description'   => 'required|string|min:10',
###             'image'               => 'required|image|mimes:jpg,jpeg,png,gif|max:2048',
###             'category_id'         => 'required|exists:shop_categories,id',
###             'supplier_id'         => 'required|exists:shop_suppliers,id',

###         ], [
###             'product_name.required'      => 'Tên sản phẩm là bắt buộc.',
###             'product_name.min'           => 'Tên sản phẩm phải từ 3 ký tự trở lên.',
###             'product_name.max'           => 'Tên sản phẩm không được vượt quá 100 ký tự.',

###             'standard_cost.required'     => 'Giá tiêu chuẩn là bắt buộc.',
###             'standard_cost.min'          => 'Giá tiêu chuẩn phải từ 3 ký tự trở lên.',
###             'standard_cost.max'          => 'Giá tiêu chuẩn không được vượt quá 17 ký tự.',

###             'list_price.required'        => 'Giá bán là bắt buộc.',
###             'list_price.min'             => 'Giá bán phải từ 3 ký tự trở lên.',
###             'list_price.max'             => 'Giá bán không được vượt quá 17 ký tự.',

###             'quantity_per_unit.required' => 'Số lượng mỗi đơn vị là bắt buộc.',
###             'quantity_per_unit.min'      => 'Số lượng phải ít nhất 1 ký tự.',
###             'quantity_per_unit.max'      => 'Số lượng không được vượt quá 17 ký tự.',

###             'discontinued.required'      => 'Trạng thái ngừng kinh doanh là bắt buộc.',
###             'discontinued.boolean'       => 'Giá trị ngừng kinh doanh không hợp lệ.',

###             'is_featured.required'       => 'Trường sản phẩm nổi bật là bắt buộc.',
###             'is_featured.boolean'        => 'Giá trị sản phẩm nổi bật không hợp lệ.',

###             'is_new.required'            => 'Trường sản phẩm mới là bắt buộc.',
###             'is_new.boolean'             => 'Giá trị sản phẩm mới không hợp lệ.',

###             'short_description.required' => 'Mô tả ngắn là bắt buộc.',
###             'short_description.min'      => 'Mô tả ngắn phải ít nhất 10 ký tự.',

###             'image.required'             => 'Ảnh sản phẩm là bắt buộc.',
###             'image.image'                => 'Tệp tải lên phải là hình ảnh.',
###             'image.mimes'                => 'Ảnh phải có định dạng: jpg, jpeg, png hoặc gif.',
###             'image.max'                  => 'Kích thước ảnh tối đa là 2MB.',
###             'category_id.required'     => 'Danh mục là bắt buộc.',
###             'category_id.exists'       => 'Danh mục không tồn tại.',

###             'supplier_id.required'     => 'Nhà cung cấp là bắt buộc.',
###             'supplier_id.exists'       => 'Nhà cung cấp không tồn tại.',

###         ]);

###         if ($validator->fails()) {
###             return redirect()->back()
###                 ->withErrors($validator)
###                 ->withInput();
###         }

###         // Lưu sản phẩm
###         $product = new ShopProduct();
###         $product->product_name = $request->product_name;
###         $product->standard_cost = $request->standard_cost;
###         $product->list_price = $request->list_price;
###         $product->quantity_per_unit = $request->quantity_per_unit;
###         $product->discontinued = $request->discontinued;
###         $product->is_featured = $request->is_featured;
###         $product->is_new = $request->is_new;
###         $product->short_description = $request->short_description;
###         $product->category_id = $request->category_id;
###         $product->supplier_id = $request->supplier_id;

###         if ($request->hasFile('image')) {
###             $file = $request->file('image');
###             $newFileName = date('Ymd_His') . '_' . $file->getClientOriginalName();
###             $file->storeAs('uploads/products', $newFileName, 'public');
###             $product->image = $newFileName;
###         }

###         $product->save();

###         toastify()->success('Thêm sản phẩm thành công');
###         return redirect()->route('backend.Product.index');
###     }
### demo

<img width="1917" height="859" alt="image" src="https://github.com/user-attachments/assets/38bb991a-a01f-43b1-892b-f2a83fa23d86" />
