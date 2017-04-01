### 问题再现
#### 前端html
```
<html>
 <head></head>
 <body>
  <form id="addForm" name="addForm" enctype="multipart/form-data" method="post" style="padding:10px;"> 
   <div class="row"> 
    <div style="width: 50%;height: 40px;float: left;"> 
     <label class="font-md" style="float: left; margin-top:5px;">礼物名称：</label> 
     <div style="float: left; margin: -3px 10px;"> 
      <input type="text" id="giftName" name="giftName" class="form-control" /> 
     </div>
    </div> 
    <div style="width: 50%;height: 40px;float: left;"> 
     <label class="font-md" style="float: left; margin-top:5px;">礼物logo：</label> 
     <div style="float: left; margin: -3px 10px;"> 
      <input type="file" name="giftImgUrl" id="giftImgUrl" /> 
     </div>
    </div>
   </div> 
   <div class="row"> 
    <div style="width: 50%;height: 40px;float: left;"> 
     <label class="font-md" style="float: left; margin-top:5px;">礼物单价（分Z币）：</label> 
     <div style="float: left; margin: 2px 10px;"> 
      <input type="text" id="giftPrice" name="giftPrice" class="form-control" /> 
     </div>
    </div> 
    <div style="width: 50%;height: 40px;float: left;"> 
     <label class="font-md" style="float: left; margin-top:5px;">动画名称：</label> 
     <div style="float: left; margin: -3px 10px;"> 
      <input type="text" id="animationName" name="animationName" class="form-control" /> 
     </div>
    </div>
   </div>
  </form>
 </body>
</html>
```
#### 前端js代码
```
$('#saveGiftBtn').on('click', function() {
			var price = $.trim($('#giftPrice').val());
			if(!(/^(\+|-)?\d+$/.test(price)) || price<0){
				alert("礼物单价必须为非负整数！");
				return;
			}
			var formData = new FormData($("#addForm")[0]);
			$.ajax({
				url : window.baseurl + '/rest/livesGift/addLivesGift',
				type : 'post',
				contentType : false,
				processData : false,
				data : formData,
				dataType : 'json',
				success : function(data) {
					if (data.resCode == 200) {
						alert("保存成功！");
						$("#addForm")[0].reset();
						$("#add-modal").modal("hide");
						$("#searchBtn").click();
					} else {
						alert("保存失败！");
					}
				},
				error : function(msg) {
					alert('操作失败!');
				}
			});
		});
```
#### 后端接收请求的java代码
```
##### LivesGiftController.java
@RequestMapping("addLivesGift")
	@ResponseBody
	public void addLivesGift(HttpServletRequest request, LivesGift livesGift) {
		String qiniuDomain = PropertiesUtil.getProStr(PropertiesUtil.pro, "img_address");
		Auth auth = Auth.create(Consts.accessKey, Consts.secretKey);
		try {
			MultipartHttpServletRequest multipartRequest = (MultipartHttpServletRequest) request;
			MultipartFile giftLogo = multipartRequest.getFile("giftImgUrl");

			if (giftLogo.getSize() != 0) {
				String bucket = PropertiesUtil.getProStr(PropertiesUtil.pro, "bucket");
				InputStream inputStream = giftLogo.getInputStream();
				String filenameOriginal = giftLogo.getOriginalFilename();
				String newName = UUID.randomUUID() + filenameOriginal.substring(filenameOriginal.lastIndexOf("."));
				new Thread(new UploadQiniuCDN(newName, inputStream, auth, bucket)).start();
				livesGift.setGiftImgUrl(qiniuDomain.concat(newName));
			}
		} catch (Exception e) {
			e.printStackTrace();
		}
		this.livesGiftService.addLivesGift(livesGift);
	}

##### LivesGift.java
package com.witcool.admin.pojo;
public class LivesGift {

	private Integer id;

	private String giftName;

	private String giftImgUrl;

	private Integer giftPrice;

	private String animationName;
	
	private Integer deleted;

	private Integer status;

	private String appstoreGiftId;

	private Date createTime;

	private Date updateTime;

        setter/getter...
}

```

### 问题：
#### 原来是bean中的giftImgUrl字段跟multipartRequest.getFile("giftImgUrl")重名了
### 解决：
#### 参数换一个名字就好了