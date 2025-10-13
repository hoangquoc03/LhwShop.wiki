## ORM là gì?

ORM (Object-Relational Mapping) là kỹ thuật (hoặc thư viện/framework) giúp chuyển đổi dữ liệu giữa cơ sở dữ liệu quan hệ (RDBMS) và ngôn ngữ lập trình hướng đối tượng (OOP).

Thay vì viết trực tiếp SQL query (INSERT, SELECT, UPDATE...), bạn làm việc với object/class trong code. ORM sẽ dịch ngầm các thao tác đó thành SQL và chạy trên database.
## Thực hiện:
### B1: key generate
php artisan key:generate
### B2: migrate
php artisan migrate
### B3: db:seed
php artisan db:seed

## Ví dụ: migrate
### // Validate dữ liệu nhập vào cho khách hàng
###         $validator = Validator::make($request->all(), [
###             'username'    => 'required|string|min:3|max:100|unique:shop_customers,username',
###             'last_name'   => 'required|string|min:1|max:100',
###             'first_name'  => 'required|string|min:1|max:100',
###             'gender'      => 'required|integer|in:0,1', // 0 = Nữ, 1 = Nam
###             'email'       => 'required|email|unique:shop_customers,email',
###             'phone'       => 'required|string|max:20|unique:shop_customers,phone',
###             'avatar'      => 'nullable|image|max:2048',
###             'status'      => 'required|integer|in:0,1'
###         ], [
###             'username.required' => 'Tên đăng nhập là bắt buộc.',
###             'username.unique'   => 'Tên đăng nhập đã tồn tại.',
###             'last_name.required' => 'Họ là bắt buộc.',
###             'first_name.required'=> 'Tên là bắt buộc.',
###             'gender.required'    => 'Giới tính là bắt buộc.',
###             'gender.in'          => 'Giới tính không hợp lệ.',
###             'email.required'     => 'Email là bắt buộc.',
###             'email.email'        => 'Email không hợp lệ.',
###             'email.unique'       => 'Email đã tồn tại.',
###             'phone.required'     => 'Số điện thoại là bắt buộc.',
###             'phone.unique'       => 'Số điện thoại đã tồn tại.',
###             'avatar.image'       => 'Ảnh đại diện phải là file ảnh.',
###             'avatar.max'         => 'Ảnh đại diện không được vượt quá 2MB.',
###             'status.required'    => 'Trạng thái là bắt buộc.',
###         ]);

###         if ($validator->fails()) {
###             return redirect()->back()
###                 ->withErrors($validator)
###                 ->withInput();
###         }

###         // Tạo khách hàng mới
###         $customer = new ShopCustomer();
###         $customer->username   = $request->username;
###         $customer->last_name  = $request->last_name;
###         $customer->first_name = $request->first_name;
###         $customer->gender     = $request->gender;
###         $customer->email      = $request->email;
###         $customer->phone      = $request->phone;
###         $customer->status     = $request->status;

###         // Xử lý avatar
###         if ($request->hasFile('avatar')) {
###             $fileName = time() . '_' . $request->file('avatar')->getClientOriginalName();
###             $request->file('avatar')->storeAs('uploads/customers/avatar/', $fileName, 'public');
###             $customer->avatar = 'uploads/customers/avatar/' . $fileName;
###         } else {
###             // Nếu không upload avatar → gán mặc định
###             $customer->avatar = 'uploads/users/avatar/avatar-default-nam.jpg';
###         }

###         $customer->save();

###         toastify()->success('Thêm khách hàng thành công');
###         return redirect()->route('backend.ShopCustomer.index');

## Ảnh minh họa 
<img width="1256" height="803" alt="image" src="https://github.com/user-attachments/assets/a853d0db-0d14-4a15-8480-8a324524f4c1" />


