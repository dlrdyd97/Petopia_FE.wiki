## ✔️ 지도
* 카카오맵 API 연동 ( 마커 , 인포윈도우 , 클러스터러 적용 )
* DB에 저장되어있는 장소데이터를 가져와 위도와 경도를 바탕으로 지도에 마커를 표시 ( 마커는 카테고리별 분류 , 지역별 분류 )
* ``JPA``를 이용하여 DB에 저장된 장소 정보를 가져옴
* 마커 클릭 시 인포윈도우 열림
* 인포윈도우 클릭 시 해당 업체 상세정보 페이지로 이동
* 지도 확대 축소 시 클러스터러 적용 ( 마커 클러스터러 클릭이벤트 추가 )
* 지역 선택 시 해당 지역으로 이동 후 마커 표시

## 📷 사진
<details>
  <summary><b>지도 1 ( 마커 , 인포윈도우 )</b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/71a347b8-6878-4715-ab12-032e250c31b6">
</div>
</details>
<details>
  <summary><b>지도 2 ( 클러스터러 )</b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/03f84bb2-69bd-48e3-bebc-f2524e96eb82">
</div>
</details>
<details>
  <summary><b>지도 3 ( 지역 선택 )</b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/30b21c28-5370-4075-b919-097263c0f40b">
</div>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/0f8b3459-c866-40d1-b1ba-d25cd6169ac1">
</div>
</details>


## 💻 코드
<details>
  <summary><b>MapDTO.java</b></summary>
<div markdown="1">

```java
@Getter
@Setter
@Entity
@Table(name = "place_info")
public class MapDTO {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(name = "facility_name")
    private String facility_name;

    @Column(name = "category1")
    private String category1;

    @Column(name = "category2")
    private String category2;

    @Column(name = "category3")
    private String category3;

    @Column(name = "city_name")
    private String city_name;

    @Column(name = "county_name")
    private String county_name;

    @Column(name = "town_name")
    private String town_name;

    @Column(name = "village_name")
    private String village_name;

    @Column(name = "address_number")
    private String address_number;

    @Column(name = "road_name")
    private String road_name;

    @Column(name = "building_number")
    private String building_number;

    @Column(name = "lat")
    private Double lat;

    @Column(name = "lng")
    private Double lng;

    @Column(name = "postal_code")
    private Integer postal_code;

    @Column(name = "road_address")
    private String road_address;

    @Column(name = "lot_address")
    private String lot_address;

    @Column(name = "phone_number")
    private String phone_number;

    @Column(name = "homepage")
    private String homepage;

    @Column(name = "holiday")
    private String holiday;

    @Column(name = "operation_time")
    private String operation_time;

    @Column(name = "parking_info")
    private String parking_info;

    @Column(name = "admission_price_info")
    private String admission_price_info;

    @Column(name = "pet_companion_info")
    private String pet_companion_info;

    @Column(name = "pet_only_info")
    private String pet_only_info;

    @Column(name = "animal_size_info")
    private String animal_size_info;

    @Column(name = "pet_restriction_info")
    private String pet_restriction_info;

    @Column(name = "indoor_facility_info")
    private String indoor_facility_info;

    @Column(name = "outdoor_facility_info")
    private String outdoor_facility_info;

    @Column(name = "place_description")
    private String place_description;

    @Column(name = "pet_companion_additional_fee")
    private String pet_companion_additional_fee;

    @Column(name = "last_updated_date")
    private String last_updated_date;
}
```

</div>
</details>


<details>
  <summary><b>MapRepository.java</b></summary>
<div markdown="1">     
  
```java
public interface MapRepository extends JpaRepository<MapDTO, Long> {

	public Optional<MapDTO> findByLatAndLng(Double lat, Double lng);
	
}
```

</div>
</details>


<details>
  <summary><b>MapService.java</b></summary>
<div markdown="1">     
  
```java
public interface MapService {

	public List<MapDTO> getmaplist();

	public MapDTO findByLatAndLng(Double lat, Double lng);
	
	public MapDTO findplace(Long id);
	
}
```

</div>
</details>


<details>
  <summary><b>MapServiceImpl.java</b></summary>
<div markdown="1">     
  
```java
@Service
public class MapServiceImpl implements MapService {

	private MapRepository mapRepository;

	public MapServiceImpl(MapRepository mapRepository) {
		this.mapRepository = mapRepository;
	}

	// 전체 장소데이터 불러오기
	@Override
	public List<MapDTO> getmaplist() {
		return mapRepository.findAll();
	}
	

	// 위도 경도가 일치하는 장소 찾기
	@Override
	public MapDTO findByLatAndLng(Double lat, Double lng) {
		MapDTO mapDTO=new MapDTO();
		Optional<MapDTO> dto = mapRepository.findByLatAndLng(lat, lng);
		if (dto.isPresent()) {
			mapDTO=dto.get();
		}
		return mapDTO;
	}
	
	// id값을 가지고 장소 찾기
	@Override
	public MapDTO findplace(Long id) {
		MapDTO mapDTO=new MapDTO();
		Optional<MapDTO> dto = mapRepository.findById(id);
		if (dto.isPresent()) {
			mapDTO=dto.get();
		}
		return mapDTO;
	}

}
```

</div>
</details>


<details>
  <summary><b>MapController.java</b></summary>
<div markdown="1">     
  
```java
@RestController
public class MapController {

	private MapServiceImpl mapServiceImpl;

	public MapController(MapServiceImpl mapServiceImpl) {
		this.mapServiceImpl = mapServiceImpl;
	}

	@RequestMapping("/maplist")
	public List<MapDTO> mapServiceList() {
		return mapServiceImpl.getmaplist();
	}
//
//	@RequestMapping("/getplace")
//	public MapDTO mapPlace(@RequestParam("lat") double lat, @RequestParam("lng") double lng) {
//		return mapServiceImpl.findByLatAndLng(lat, lng);
//	}
	
	@RequestMapping("/getplace")
	public MapDTO mapPlace(@RequestParam("id") Long id) {
		return mapServiceImpl.findplace(id);
	}

}
```

</div>
</details>






