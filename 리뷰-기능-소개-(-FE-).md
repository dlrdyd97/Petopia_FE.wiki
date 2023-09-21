## ✔️ 리뷰
* 카카오맵 API 연동 ( 마커 , 인포윈도우 , 클러스터러 적용 )
* ``JPA``를 이용하여 DB에 저장된 업체 정보를 가져옴
* 리뷰 별점과 리뷰 개수 출력
* 리뷰 작성 기능 ( 회원 전용 )
* 리뷰 후기 출력 ( 사진 , 별점 포함 )
* 리뷰 후기 사용자 맞춤 정렬 기능 ( 최신 순 , 오랜된순  , 별점 높은 순 , 별점 낮은 순 )
* 신고 기능 ( 회원 전용 )

## 📷 사진
<details>
  <summary><b>리뷰 1 ( 업체 상세정보 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/50c92328-b5eb-4daa-949a-22eaf46af6aa">
</div>
</details>

<details>
  <summary><b>리뷰 2 ( 리뷰 후기 및 정렬 기능 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/f81ad6ea-bf5c-4b4b-af7f-3dec432c5bfd">
</div>
</details>

<details>
  <summary><b>리뷰 3 ( 리뷰 신고 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/9dadbc49-7db5-4c22-948e-c93b4b9dfc2e">
</div>
</details>

<details>
  <summary><b>리뷰 4 ( 리뷰 작성 ) </b></summary>
<div>
<img src="https://github.com/dlrdyd97/Petopia_BE/assets/121559376/a5fd177d-8c79-40b3-9b20-914eacc6ac73">
</div>
</details>



## 💻 코드
<details>
  <summary><b>MapReviewDTO.java</b></summary>
<div markdown="1">

```java
@Getter
@Setter
@Entity
@Table(name = "reviews")
public class MapReviewDTO {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "writer_email", referencedColumnName = "email", foreignKey = @ForeignKey(name = "FK_reviews_writer_email"))
    private UsersDTO writer;

    @Column(name = "rating", nullable = false)
    private Integer rating;

    @Column(name = "content")
    private String content;
    
    @Column(name = "medical_cost")
    private Integer medicalCost;
    
    @Column(name = "surgery_cost")
    private Integer surgeryCost;

    @Column(name = "cost", nullable = false)
    private Integer cost;
    
    @Column(name = "report_count", nullable = false, columnDefinition = "INT DEFAULT 0")
    private int reportCount;
    
    @ManyToOne
    @JoinColumn(name = "location_id", referencedColumnName = "id", foreignKey = @ForeignKey(name = "FK_reviews_location_id"))
    private MapDTO location;

    @Column(name = "updated_at", nullable = false)
    private LocalDateTime updatedAt;

    @Enumerated(EnumType.STRING)
    @Column(name = "price_level", nullable = false)
    private PriceLevel priceLevel;
    
    @Column(name = "report_status", nullable = false, columnDefinition = "INT DEFAULT 0")
    private int reportStatus;
    
	@Transient
	private String username;
	
	@Transient
	private Long mapid;
	
    
    public enum PriceLevel {
        CHEAP,
        MODERATE,
        EXPENSIVE
    }
}
```

</div>
</details>


<details>
  <summary><b>MapReviewRepository.java</b></summary>
<div markdown="1">     
  
```java
public interface MapReviewRepository extends JpaRepository<MapReviewDTO, Long> {

	List<MapReviewDTO> findByLocation(MapDTO mapdto);

	List<MapReviewDTO> findByLocationOrderByUpdatedAtDesc(MapDTO mapdto);

	List<MapReviewDTO> findByLocationOrderByRatingDescUpdatedAtDesc(MapDTO mapdto);
	
	List<MapReviewDTO> findByLocationOrderByRatingAscUpdatedAtDesc(MapDTO mapdto);

	@Modifying
	@Transactional
	@Query(value="update reviews set report_count = report_count + 1 where id = :id", nativeQuery=true)
	public void reportReview(Long id);

	void deleteByWriter_email(String writer_email);


	@Modifying
	@Transactional
	@Query(value="update reviews set report_count = report_count - 1 where id = :id", nativeQuery=true)
	void deleteReportReview(Long id);

	List<MapReviewDTO> getByWriter_email(String writer_email);
	
	int countByWriterEmail(String writerEmail);
	
	@Modifying
	@Transactional
    @Query(value="UPDATE reviews SET report_status = report_status + 1 WHERE id = :reviewId", nativeQuery=true)
    void incrementReportStatus(@Param("reviewId") Long reviewId);

}
```

</div>
</details>


<details>
  <summary><b>MapReviewService.java</b></summary>
<div markdown="1">     
  
```java
public interface MapReviewService {
	
	public Long insertReview(MapReviewDTO mapReviewDTO);
	
	public void reviewimgupload(String uploadfiles,Long num);
	
	public List<MapReviewDTO> reviewList(Long id,int num);

	public List<ReviewImgDTO> reviewImgList(Long id);
	
	public List<ReviewImgDTO> reviewReportImg(Long id);
	
	int countByWriterEmail(String writerEmail);
	
	void incrementReportStatus(Long reviewId);
}
```

</div>
</details>


<details>
  <summary><b>MapReviewServiceImpl.java</b></summary>
<div markdown="1">     
  
```java
@Service
public class MapReviewServiceImpl implements MapReviewService {

	private MapReviewRepository mapReviewRepository;
	private UserRepository userRepository;
	private MapRepository mapRepository;
	private ReviewImgRepository reviewImgRepository;
	private AdminReportRepository boardReportRepository;

	public MapReviewServiceImpl(MapReviewRepository mapReviewRepository, UserRepository userRepository,
			MapRepository mapRepository, ReviewImgRepository reviewImgRepository, AdminReportRepository boardReportRepository) {
		this.mapReviewRepository = mapReviewRepository;
		this.userRepository = userRepository;
		this.mapRepository = mapRepository;
		this.reviewImgRepository = reviewImgRepository;
		this.boardReportRepository = boardReportRepository;
	}

	@Override
	public Long insertReview(MapReviewDTO mapReviewDTO) {

		UsersDTO dto = new UsersDTO();
		MapDTO map = new MapDTO();
		Optional<UsersDTO> userdto = userRepository.findById(mapReviewDTO.getUsername());
		if (userdto.isPresent()) {
			dto = userdto.get();
		}

		Optional<MapDTO> mapdto = mapRepository.findById(mapReviewDTO.getMapid());
		if (mapdto.isPresent()) {
			map = mapdto.get();
		}

		mapReviewDTO.setLocation(map);
		mapReviewDTO.setUpdatedAt(LocalDateTime.now());
		mapReviewDTO.setWriter(dto);
		return mapReviewRepository.save(mapReviewDTO).getId();

	}

	@Override
	public void reviewimgupload(String uploadfiles, Long num) {
		MapReviewDTO mapdto = new MapReviewDTO();
		Optional<MapReviewDTO> reviewdto = mapReviewRepository.findById(num);
		if (reviewdto.isPresent()) {
			mapdto = reviewdto.get();
		}

		ReviewImgDTO dto = new ReviewImgDTO();
		dto.setImageUrl(uploadfiles);
		dto.setReview(mapdto);
		reviewImgRepository.save(dto);
	}

	@Override
	public List<MapReviewDTO> reviewList(Long id, int num) {
		MapDTO map = new MapDTO();
		Optional<MapDTO> mapdto = mapRepository.findById(id);
		if (mapdto.isPresent()) {
			map = mapdto.get();
		}

//		return mapReviewRepository.findByLocation(map);
		if (num == 0) {
			return mapReviewRepository.findByLocationOrderByUpdatedAtDesc(map);
		} else if (num == 1) {
			return mapReviewRepository.findByLocation(map);
		} else if (num == 2) {
			return mapReviewRepository.findByLocationOrderByRatingDescUpdatedAtDesc(map);
		} else if (num == 3) {
			return mapReviewRepository.findByLocationOrderByRatingAscUpdatedAtDesc(map);
		} else {
			return mapReviewRepository.findByLocation(map);
		}

	}

	@Override
	public List<ReviewImgDTO> reviewImgList(Long id) {

		List<ReviewImgDTO> imgdto = new ArrayList<>();

		MapDTO map = new MapDTO();
		Optional<MapDTO> mapdto = mapRepository.findById(id);
		if (mapdto.isPresent()) {
			map = mapdto.get();
		}

		List<MapReviewDTO> dto = mapReviewRepository.findByLocation(map);
		for (int i = 0; i < dto.size(); i++) {
			List<ReviewImgDTO> reviewdtos = reviewImgRepository.findByReview(dto.get(i));

			if (reviewdtos != null && !reviewdtos.isEmpty()) {
				imgdto.addAll(reviewdtos);
			}
		}

		return imgdto;
	}

	public void deleteByWriter_email(String user_email) {
		String Writer_email = user_email;
		mapReviewRepository.deleteByWriter_email(Writer_email);
		
	}
	
	// 게시글 신고 감소
	public void deleteReportReview(Long id) {
		mapReviewRepository.deleteReportReview(id);
	}


	public List<MapReviewDTO> getByWriter_email(String email) {
		return mapReviewRepository.getByWriter_email(email);
	}

	public void deleteReview(Long id) {
		// TODO Auto-generated method stub
		
	}

	public void deleteById(Long id) {
		mapReviewRepository.deleteById(id);
		
	}

//	@Transactional
//	// 리뷰 삭제
//	public void deleteReview(Long id) {
//		reviewImgRepository.deleteByReview_id(id);
//		boardReportRepository.deleteAllByMap_review_id(id);
//		mapReviewRepository.deleteById(id);
//	}
	
	
	@Override
	public List<ReviewImgDTO> reviewReportImg(Long id) {
		MapReviewDTO reviewDTO = new MapReviewDTO();
		Optional<MapReviewDTO> dto = mapReviewRepository.findById(id);
		if (dto.isPresent()) {
			reviewDTO = dto.get();
		}
		return reviewImgRepository.findByReview(reviewDTO);
	}

	@Override
	public int countByWriterEmail(String writerEmail) {
		return mapReviewRepository.countByWriterEmail(writerEmail);
	}

	@Override
	public void incrementReportStatus(Long reviewId) {
		mapReviewRepository.incrementReportStatus(reviewId);
	}

}
```

</div>
</details>


<details>
  <summary><b>MapReviewController.java</b></summary>
<div markdown="1">     
  
```java
@RestController
public class MapReviewController {

	private MapReviewServiceImpl mapReviewServiceImpl;

	Long reviewid;

	@Value("${spring.servlet.multipart.location}")
	String uploadDir;

	public MapReviewController(MapReviewServiceImpl mapReviewServiceImpl) {
		this.mapReviewServiceImpl = mapReviewServiceImpl;
	}

	@RequestMapping("/mapReviewWrite")
	public void insertinquiry(@RequestBody MapReviewDTO mapReviewDTO) {
		reviewid = mapReviewServiceImpl.insertReview(mapReviewDTO);
	}

	@ResponseBody
	@RequestMapping("/mapReviewImgUpload")
	public void upload(@RequestParam MultipartFile[] uploadfiles) throws IOException {
		for (MultipartFile file : uploadfiles) {
			if (!file.isEmpty()) {
				File storedFilename = new File(UUID.randomUUID().toString());
				file.transferTo(storedFilename);
				mapReviewServiceImpl.reviewimgupload(storedFilename.toString(), reviewid);
			}
		}
	}

	@RequestMapping("/mapReviewList")
	public List<MapReviewDTO> mapReviewList(@RequestParam("id") Long id, @RequestParam("num") int num) {
		return mapReviewServiceImpl.reviewList(id, num);
	}

	@RequestMapping("/mapImgList")
	public List<ReviewImgDTO> mapImgList(@RequestParam("id") Long id) {
		return mapReviewServiceImpl.reviewImgList(id);
	}

	@RequestMapping("/mapReportImg")
	public List<ReviewImgDTO> mapReportImg(@RequestParam("id") Long id) {
		return mapReviewServiceImpl.reviewReportImg(id);
	}

	@RequestMapping("/mapReviewCount")
	public int mapReviewCountByWriterEmail(@RequestParam("email") String email) {
		return mapReviewServiceImpl.countByWriterEmail(email);
	}
	
	@RequestMapping("/reportprocess")
	public void reviewReportProcess(@RequestBody MapReviewDTO mapReviewDTO) {
		mapReviewServiceImpl.incrementReportStatus(mapReviewDTO.getId());
	}

}
```

</div>
</details>

<details>
  <summary><b>ReviewImgDTO.java ( 리뷰 이미지 )</b></summary>
<div markdown="1">     
  
```java
@Getter
@Setter
@Entity
@Table(name = "review_images")
public class ReviewImgDTO {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @ManyToOne
    @JoinColumn(name = "review_id", referencedColumnName = "id", foreignKey = @ForeignKey(name = "FK_review_images_review_id"))
    private MapReviewDTO review;

    @Column(name = "image_url", nullable = false)
    private String imageUrl;
}

```

</div>
</details>

<details>
  <summary><b>ReviewImgRepository.java</b></summary>
<div markdown="1">     
  
```java

public interface ReviewImgRepository extends JpaRepository<ReviewImgDTO, Long> {

	void deleteAllByReview(MapReviewDTO review);

	List<ReviewImgDTO> findByReview(MapReviewDTO dto);

	void deleteByReview_id(Long review_id);

}
```

</div>
</details>




