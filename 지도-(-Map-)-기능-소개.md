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
  <summary><b>Home.js</b></summary>
<div markdown="1">

```javascript
import React, { useEffect, useState } from "react";
import Slider from "react-slick";
import "../Styles/Home.css";
import "slick-carousel/slick/slick.css";
import "slick-carousel/slick/slick-theme.css";
import Header from "../Components/Header.js";
import Footer from "../Components/Footer.js";
import BgLeft from "../Components/BgLeft.js";
import Board from "../Components/HomeBestBoard/Board";
import { NavLink, Link } from "react-router-dom";
import Kakao from "../Map/Kakao.js";
import axios from "axios";
import RecommendCard from "../Components/RecomendComponent/RecommendCard";
import "bootstrap/dist/css/bootstrap.css";
import styled from "styled-components";
import RecommendBest from "../Components/RecomendComponent/Recomend_best";
import { BsHandThumbsUp } from "react-icons/bs";

const NoticeContainer = styled.div`
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  width: 95%;
`;

const BoardWrapper = styled.div`
  display: flex;
  align-items: center;
  flex-direction: column;
  width: 100%;
`;

const StyledLink = styled(Link)`
  text-decoration: none;
  color: black;
  width: 100%;
`;

const slides = [
  {
    id: 1,
    image: "/img/Petopia_slide1.png",
  },
  {
    id: 2,
    image: "/img/Petopia_slide2.png",
  },
  {
    id: 3,
    image: "/img/Petopia_slide3.png",
  },
  {
    id: 4,
    image: "/img/Petopia_slide4.png",
  },
];

const Home = () => {
  const settings = {
    infinite: true,
    speed: 500,
    slidesToShow: 1,
    slidesToScroll: 1,
    autoplay: true,
    autoplaySpeed: 4000, // 4초 간격
    dots: true, // 점 표시 활성화
    arrows: false, // 좌우 화살표 비활성화
  };

  // 카테고리 분류 useState
  const [maplist1, setMaplist1] = useState([]);
  const [maplist2, setMaplist2] = useState([]);
  const [maplist3, setMaplist3] = useState([]);
  const [maplist4, setMaplist4] = useState([]);
  const [maplist5, setMaplist5] = useState([]);
  const [maplist6, setMaplist6] = useState([]);
  const [maplist7, setMaplist7] = useState([]);
  const [maplist8, setMaplist8] = useState([]);
  const [maplist9, setMaplist9] = useState([]);
  const [maplist10, setMaplist10] = useState([]);
  const [maplist11, setMaplist11] = useState([]);
  const [maplist12, setMaplist12] = useState([]);

  // DB로부터 특정지역의 카테고리(업소)를 불러오기 위한 useState
  const [city, setCity] = useState("서울특별시"); // 지역1 DB 컬럼 city_name에 해당
  const [county, setCounty] = useState("강남구"); // 지역2 DB 컬럼 county_name에 해당

  useEffect(() => {
    getMapList(); // 메인페이지 랜더링시 DB데이터 받아오는 함수 호출 ( 지역 선택시 )
  }, [city, county]);

  // DB로부터 장소 받아오기
  const getMapList = () => {
    axios
      .get("/maplist", {})
      .then((res) => {
        const { data } = res;
        const category1 = []; // 동물병원
        const category2 = []; // 동물약국
        const category3 = []; // 문예회관
        const category4 = []; // 미술관
        const category5 = []; // 미용
        const category6 = []; // 박물관
        const category7 = []; // 반려동물용품
        const category8 = []; // 식당
        const category9 = []; // 여행지
        const category10 = []; // 위탁관리
        const category11 = []; // 카페
        const category12 = []; // 펜션

        // db로부터 데이터 받아올 때 카테고리 분류하는 작업
        for (var i = 0; i < data.length; i++) {
          if (
            data[i].category3 === "동물병원" &&
            data[i].city_name === city &&
            data[i].county_name === county
            // data[i].category3 === "여행지"
          ) {
            category1.push(data[i]);
          } else if (
            data[i].category3 === "동물약국" &&
            data[i].city_name === city &&
            data[i].county_name === county
          ) {
            category2.push(data[i]);
          } else if (
            // 문예회관 데이터 1000개이하 county_name선택 무관 전체출력
            data[i].category3 === "문예회관" &&
            data[i].city_name === city
          ) {
            category3.push(data[i]);
          } else if (
            // 미술관 데이터 1000개이하 county_name선택 무관 전체출력
            data[i].category3 === "미술관" &&
            data[i].city_name === city
          ) {
            category4.push(data[i]);
          } else if (
            data[i].category3 === "미용" &&
            data[i].city_name === city &&
            data[i].county_name === county
          ) {
            category5.push(data[i]);
          } else if (
            data[i].category3 === "박물관" &&
            data[i].city_name === city &&
            data[i].county_name === county
          ) {
            category6.push(data[i]);
          } else if (
            data[i].category3 === "반려동물용품" &&
            data[i].city_name === city &&
            data[i].county_name === county
          ) {
            category7.push(data[i]);
          } else if (data[i].category3 === "식당") {
            // 식당 데이터는 14개 지역선택 무관 전체출력
            category8.push(data[i]);
          } else if (
            // 여행지 데이터 1000개이하 county_name선택 무관 전체출력
            data[i].category3 === "여행지" &&
            data[i].city_name === city
          ) {
            category9.push(data[i]);
          } else if (data[i].category3 === "위탁관리") {
            // 위탁관리 데이터 100개이하 지역선택 무관 전체출력
            category10.push(data[i]);
          } else if (
            // 카페 데이터 1000개이하 county_name선택 무관 전체출력
            data[i].category3 === "카페" &&
            data[i].city_name === city
          ) {
            category11.push(data[i]);
          } else if (
            // 펜션 데이터 1000개이하 county_name선택 무관 전체출력
            data[i].category3 === "펜션" &&
            data[i].city_name === city
          ) {
            category12.push(data[i]);
          }
        }

        setMaplist1(category1);
        setMaplist2(category2);
        setMaplist3(category3);
        setMaplist4(category4);
        setMaplist5(category5);
        setMaplist6(category6);
        setMaplist7(category7);
        setMaplist8(category8);
        setMaplist9(category9);
        setMaplist10(category10);
        setMaplist11(category11);
        setMaplist12(category12);
      })
      .catch((e) => {
        console.error(e);
      });
  };

  const [travelBestData, setTravelBestData] = useState([
    { id: 0, likes: 0, title: "", author: { profileImage: "" } },
  ]);

  useEffect(() => {
    callTravelBest();
  }, []);

  const callTravelBest = () => {
    axios
      .post("/travelboard/travelbest5", {
        category: "TRAVEL",
      })
      .then((res) => {
        setTravelBestData(res.data);
      })
      .catch((err) => console.log(err));
  };
  const imagePath = "/uploadimgs/";
  const MAX_BESTTITLE_LENGTH = 37;
  const MAX_TITLE_LENGTH = 11;
  return (
    <>
      <BgLeft />
      <main>
        <Header />
        <section>
          <div className="homeSlider">
            <Slider {...settings}>
              {slides.map((slide) => (
                <div key={slide.id}>
                  <img className="homeSlideImg" src={slide.image} />
                </div>
              ))}
            </Slider>
          </div>

          {/*지도 코드 들어갈 위치 */}
          <div className="containerIh">
            <div className="mapContainer">
              <Kakao
                maplist1={maplist1}
                maplist2={maplist2}
                maplist3={maplist3}
                maplist4={maplist4}
                maplist5={maplist5}
                maplist6={maplist6}
                maplist7={maplist7}
                maplist8={maplist8}
                maplist9={maplist9}
                maplist10={maplist10}
                maplist11={maplist11}
                maplist12={maplist12}
                city={city}
                setCity={setCity}
                county={county}
                setCounty={setCounty}
              />
            </div>
          </div>

          {/* 여행지 추천 div */}

          <div className="recommendation">
            <div style={{ marginTop: "10px" }}></div>
            {/* <span className="bestcrown">👑</span> */}
            <div className="recommendation-title" style={{ width: "89%" }}>
              <p>👑 이번 주 Best 👑</p>
            </div>
            {/* <NavLink to="/recomend_best" className="home-recommend-link">
              <div className="image-wrapper">
                <img src="img/recommend_best2.png" alt="image" />
              </div>
              <div className="boardTitle">
                <h7>양양 여행코스 추천!!</h7>
              </div>
              <div className="image-map-go">
                <p>자세히 보기</p>
              </div>
              <div className="stars-wrapper">
                <span className="star">&#9733;</span>
                <span className="star">&#9733;</span>
                <span className="star">&#9733;</span>
                <span className="star">&#9733;</span>
                <span className="star">&#9733;</span>
              </div>
            </NavLink> */}

            {travelBestData.length !== 0 &&
            travelBestData[0].id !== undefined ? (
              <RecommendBest
                id={
                  travelBestData[0].id !== undefined
                    ? travelBestData[0].id
                    : null
                }
                picture={
                  travelBestData[0].thumbnailImage !== undefined
                    ? imagePath + travelBestData[0].thumbnailImage
                    : null
                }
                title={
                  travelBestData[0].title.length > MAX_BESTTITLE_LENGTH
                    ? travelBestData[0].title.slice(0, MAX_BESTTITLE_LENGTH) +
                      "..."
                    : travelBestData[0].title
                }
                recommends={travelBestData[0].recommends}
                writerimg={travelBestData[0].author.profileImage}
                writer={travelBestData[0].author.nickname}
                view={travelBestData[0].views}
                like={travelBestData[0].likes}
              />
            ) : null}
          </div>

          {/* <div className="homebestthumbsupDiv">
            <div>
              <BsHandThumbsUp className="homebestthumbsup" />
            </div>

            <div className="bubble">
              <span>
                {travelBestData[0].likes !== undefined
                  ? travelBestData[0].likes
                  : null}
              </span>
            </div>
          </div> */}

          {/* 커뮤니티 게시글 div */}
          <div className="recommendation">
            <div className="recommendation-title">
              <p>이번 주 인기 게시글</p>
            </div>
            {/* <Board /> */}
            <NoticeContainer>
              <BoardWrapper>
                {travelBestData.map((travelalldata) => {
                  return (
                    <StyledLink
                      to={`/recomend_best?id=${travelalldata.id}`}
                      key={travelalldata.id}
                      state={{ boardid: travelalldata.id }}
                    >
                      <RecommendCard
                        picture={
                          travelalldata.thumbnailImage !== undefined
                            ? imagePath + travelalldata.thumbnailImage
                            : null
                        }
                        title={
                          travelalldata.title.length > MAX_TITLE_LENGTH
                            ? travelalldata.title.slice(0, MAX_TITLE_LENGTH) +
                              "..."
                            : travelalldata.title
                        }
                        recommends={travelalldata.recommends}
                        writerimg={travelalldata.author.profileImage}
                        writer={travelalldata.author.nickname}
                        view={travelalldata.views}
                        like={travelalldata.likes}
                        createdat={travelalldata.createdAt}
                      />
                    </StyledLink>
                  );
                })}
              </BoardWrapper>
            </NoticeContainer>
          </div>
        </section>
        <Footer />
      </main>
    </>
  );
};

export default Home;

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
  <summary><b>Kakao.js</b></summary>
<div markdown="1">     
  
```javascript
import React, { useEffect, useState } from "react";
import {
  Map,
  MapMarker,
  MarkerClusterer,
  CustomOverlayMap,
} from "react-kakao-maps-sdk";
import "./Kakao.css";
import MapModal from "../Modal/MapModal";
import "../Modal/MapModal.css";
import { useNavigate } from "react-router-dom";

const Kakao = ({
  maplist1,
  maplist2,
  maplist3,
  maplist4,
  maplist5,
  maplist6,
  maplist7,
  maplist8,
  maplist9,
  maplist10,
  maplist11,
  maplist12,
  city,
  setCity,
  county,
  setCounty,
}) => {
  const navigate = useNavigate();

  // -----모달창 관련 코드 시작
  const [modalOpen, setModalOpen] = useState(false);

  const openModal = () => {
    setModalOpen(true);
  };
  const closeModal = () => {
    setModalOpen(false);
  };
  // -----모달창 구현 끝

  // -----현재 위치 받아오기 시작-----

  const [maplevel, setMaplevel] = useState(5); // 지역 클릭시 지도레벨 초기화를 위한 useState

  const [location, setLocation] = useState({
    latitude: 37.498004414546934,
    longitude: 127.02770621963765,
  }); // 현재 위치를 저장할 useState , default 위치는 37, 127

  // useEffect(() => {
  //   navigator.geolocation.getCurrentPosition(successHandler, errorHandler); // 성공시 successHandler, 실패시 errorHandler 함수가 실행된다.
  // }, []);

  // const successHandler = (response) => {
  //   console.log(response); // coords: GeolocationCoordinates {latitude: 위도, longitude: 경도, …} timestamp: 1673446873903
  //   const { latitude, longitude } = response.coords;
  //   setLocation({ latitude, longitude });
  // };

  // const errorHandler = (error) => {
  //   console.log(error);
  // };
  // -----현재 위치 받아오기 종료-----

  const markerImageSrc = "http://localhost:3000/mapimg/maker.png";

  const imageSize = { width: 22, height: 26 };
  const spriteSize = { width: 36, height: 98 };

  const makerOrigin = { x: 10, y: 0 };

  const [info, setInfo] = useState(); // infowindow를 관리하기 위한 useState
  const [selectedCategory, setSelectedCategory] = useState("hospital"); // 카테고리별 로직 구현을 위한 useState
  const [place, setPlace] = useState(makerOrigin); // 카테고리별 마커 이미지를 지도에 표시하기 위한 useState
  const [makerimg, setMakerimg] = useState(
    // 카테고리별 마커 이미지 표시를 위한 useState
    // "http://localhost:3000/mapimg/hospital.png"
    markerImageSrc
  );

  useEffect(() => {
    setInfo(false); // 다른 카테고리를 누르고 다시 원래 카테고리를 눌렀을때 infowindow 가 켜져있는 버그 해결
    const hospitalMenu = document.getElementById("hospitalMenu");
    const pharmacyMenu = document.getElementById("pharmacyMenu");
    const culturalCenterMenu = document.getElementById("culturalCenterMenu");
    const artmuseumMenu = document.getElementById("artmuseumMenu");
    const beautyMenu = document.getElementById("beautyMenu");
    const museumMenu = document.getElementById("museumMenu");
    const petGoodsMenu = document.getElementById("petGoodsMenu");
    const restaurantMenu = document.getElementById("restaurantMenu");
    const travelMenu = document.getElementById("travelMenu");
    const managementMenu = document.getElementById("managementMenu");
    const cafeMenu = document.getElementById("cafeMenu");
    const pensionMenu = document.getElementById("pensionMenu");

    if (selectedCategory === "hospital") {
      // 마커 이미지를 병원으로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/hospital.png");
      // 병원 카테고리를 선택된 스타일로 변경하고
      hospitalMenu.className = "menu_selected";

      // 병원을 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다
      pharmacyMenu.className = "";
      culturalCenterMenu.className = "";
      artmuseumMenu.className = "";
      beautyMenu.className = "";
      museumMenu.className = "";
      petGoodsMenu.className = "";
      restaurantMenu.className = "";
      travelMenu.className = "";
      managementMenu.className = "";
      cafeMenu.className = "";
      pensionMenu.className = "";
    } else if (selectedCategory === "pharmacy") {
      // 마커 이미지를 약국으로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/pharmacy.png");

      // 약국을 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다
      hospitalMenu.className = "";
      pharmacyMenu.className = "menu_selected";
      culturalCenterMenu.className = "";
      artmuseumMenu.className = "";
      beautyMenu.className = "";
      museumMenu.className = "";
      petGoodsMenu.className = "";
      restaurantMenu.className = "";
      travelMenu.className = "";
      managementMenu.className = "";
      cafeMenu.className = "";
      pensionMenu.className = "";
    } else if (selectedCategory === "culturalCenter") {
      // 마커 이미지를 문예회관으로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/culturalCenter.png");

      // 문예회관을 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다
      hospitalMenu.className = "";
      pharmacyMenu.className = "";
      culturalCenterMenu.className = "menu_selected";
      artmuseumMenu.className = "";
      beautyMenu.className = "";
      museumMenu.className = "";
      petGoodsMenu.className = "";
      restaurantMenu.className = "";
      travelMenu.className = "";
      managementMenu.className = "";
      cafeMenu.className = "";
      pensionMenu.className = "";
    } else if (selectedCategory === "artmuseum") {
      // 마커 이미지를 미술관으로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/artmuseum.png");

      // 미술관을 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다

      hospitalMenu.className = "";
      pharmacyMenu.className = "";
      culturalCenterMenu.className = "";
      artmuseumMenu.className = "menu_selected";
      beautyMenu.className = "";
      museumMenu.className = "";
      petGoodsMenu.className = "";
      restaurantMenu.className = "";
      travelMenu.className = "";
      managementMenu.className = "";
      cafeMenu.className = "";
      pensionMenu.className = "";
    } else if (selectedCategory === "beauty") {
      // 마커 이미지를 미용으로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/beauty.png");

      // 미용을 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다

      hospitalMenu.className = "";
      pharmacyMenu.className = "";
      culturalCenterMenu.className = "";
      artmuseumMenu.className = "";
      beautyMenu.className = "menu_selected";
      museumMenu.className = "";
      petGoodsMenu.className = "";
      restaurantMenu.className = "";
      travelMenu.className = "";
      managementMenu.className = "";
      cafeMenu.className = "";
      pensionMenu.className = "";
    } else if (selectedCategory === "museum") {
      // 마커 이미지를 박물관으로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/museum.png");

      // 박물관을 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다
      hospitalMenu.className = "";
      pharmacyMenu.className = "";
      culturalCenterMenu.className = "";
      artmuseumMenu.className = "";
      beautyMenu.className = "";
      museumMenu.className = "menu_selected";
      petGoodsMenu.className = "";
      restaurantMenu.className = "";
      travelMenu.className = "";
      managementMenu.className = "";
      cafeMenu.className = "";
      pensionMenu.className = "";
    } else if (selectedCategory === "petGoods") {
      // 마커 이미지를 애완용품으로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/petGoods.png");

      // 애완용품을 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다

      hospitalMenu.className = "";
      pharmacyMenu.className = "";
      culturalCenterMenu.className = "";
      artmuseumMenu.className = "";
      beautyMenu.className = "";
      museumMenu.className = "";
      petGoodsMenu.className = "menu_selected";
      restaurantMenu.className = "";
      travelMenu.className = "";
      managementMenu.className = "";
      cafeMenu.className = "";
      pensionMenu.className = "";
    } else if (selectedCategory === "restaurant") {
      // 마커 이미지를 식당으로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/restaurant.png");

      // 식당을 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다

      hospitalMenu.className = "";
      pharmacyMenu.className = "";
      culturalCenterMenu.className = "";
      artmuseumMenu.className = "";
      beautyMenu.className = "";
      museumMenu.className = "";
      petGoodsMenu.className = "";
      restaurantMenu.className = "menu_selected";
      travelMenu.className = "";
      managementMenu.className = "";
      cafeMenu.className = "";
      pensionMenu.className = "";
    } else if (selectedCategory === "travel") {
      // 마커 이미지를 여행지로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/travel.png");

      // 여행지를 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다

      hospitalMenu.className = "";
      pharmacyMenu.className = "";
      culturalCenterMenu.className = "";
      artmuseumMenu.className = "";
      beautyMenu.className = "";
      museumMenu.className = "";
      petGoodsMenu.className = "";
      restaurantMenu.className = "";
      travelMenu.className = "menu_selected";
      managementMenu.className = "";
      cafeMenu.className = "";
      pensionMenu.className = "";
    } else if (selectedCategory === "management") {
      // 마커 이미지를 위탁관리로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/management.png");

      // 위탁관리 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다
      hospitalMenu.className = "";
      pharmacyMenu.className = "";
      culturalCenterMenu.className = "";
      artmuseumMenu.className = "";
      beautyMenu.className = "";
      museumMenu.className = "";
      petGoodsMenu.className = "";
      restaurantMenu.className = "";
      travelMenu.className = "";
      managementMenu.className = "menu_selected";
      cafeMenu.className = "";
      pensionMenu.className = "";
    } else if (selectedCategory === "cafe") {
      // 마커 이미지를 카페로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/cafe.png");

      // 카페를 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다

      hospitalMenu.className = "";
      pharmacyMenu.className = "";
      culturalCenterMenu.className = "";
      artmuseumMenu.className = "";
      beautyMenu.className = "";
      museumMenu.className = "";
      petGoodsMenu.className = "";
      restaurantMenu.className = "";
      travelMenu.className = "";
      managementMenu.className = "";
      cafeMenu.className = "menu_selected";
      pensionMenu.className = "";
    } else if (selectedCategory === "pension") {
      // 마커 이미지를 펜션으로 변경하고
      // setMakerimg("http://localhost:3000/mapimg/pension.png");

      // 펜션을 제외한 카테고리는 선택되지 않은 스타일로 바꿉니다

      hospitalMenu.className = "";
      pharmacyMenu.className = "";
      culturalCenterMenu.className = "";
      artmuseumMenu.className = "";
      beautyMenu.className = "";
      museumMenu.className = "";
      petGoodsMenu.className = "";
      restaurantMenu.className = "";
      travelMenu.className = "";
      managementMenu.className = "";
      cafeMenu.className = "";
      pensionMenu.className = "menu_selected";
    }
  }, [selectedCategory]);

  // 마커 표시를 위한 함수
  const EventMarkerContainer = ({ position }) => {
    return (
      <>
        {/* ----- 마커 표시 시작 ----- */}
        <MapMarker
          position={position} // 마커를 표시할 위치
          onClick={() => {
            setInfo(position);
          }} // 마커 클릭시 infowindow 출력
          image={{
            // 마커 이미지 옵션
            src: makerimg,
            size: imageSize,
            options: {
              spriteSize: spriteSize,
              spriteOrigin: place,
            },
          }}
          zIndex={-1} // 마커가 infoWindow 보다 위에 찍히는 상황 방지
        />
        {/* ----- 마커 표시 종료 ----- */}

        {/* ----- infowindow 창 시작 ----- */}
        {/* 기존 마커의 infowindow가 열린 상태에서 다른 마커를 누르면 기존 마커의 infowindow 종료 */}
        {info &&
          info.lat === position.lat &&
          info.lng === position.lng && ( // infowindow 같이켜지는 현상 해결 하기 위해 겹칠수 없는 데이터(좌표)를 조건문에 할당
            /* 마커위에 infowindow 표시 */
            <CustomOverlayMap position={position}>
              <div
                className="mapwrapinfo"
                onClick={() => {
                  navigate(`/reviewpage/${position.id}`);
                  //리뷰 페이지 or 업소 상세페이지 이동 or 모달창 보여주기
                }}
              >
                <div className="mapinfo">
                  <div className="maptitle">
                    <div className="infoellipsis">{position.facility_name}</div>
                    <div
                      className="mapclose"
                      onClick={(e) => {
                        e.stopPropagation(); // 버블링 해결
                        setInfo(false);
                      }}
                      title="닫기"
                    ></div>
                  </div>
                  <div className="mapbody">
                    <div className="infoellipsis">{position.road_address}</div>
                    <div className="jibun infoellipsis">
                      (우) {position.postal_code} (지번) {position.town_name}
                      {position.address_number}
                    </div>
                    <div>
                      {position.homepage !== "정보없음" ? (
                        position.homepage.indexOf("http") === 0 ? (
                          <>
                            <a
                              href={position.homepage}
                              target="_blank"
                              className="maplink"
                              rel="noreferrer"
                              onClick={(e) => {
                                e.stopPropagation();
                              }}
                            >
                              홈페이지
                            </a>
                          </>
                        ) : (
                          <a
                            href={"http://" + position.homepage}
                            target="_blank"
                            className="maplink"
                            rel="noreferrer"
                            onClick={(e) => {
                              e.stopPropagation();
                            }}
                          >
                            홈페이지
                          </a>
                        )
                      ) : (
                        <a
                          href="a"
                          className="maplink"
                          rel="noreferrer"
                          onClick={(e) => {
                            e.stopPropagation();
                            e.preventDefault();
                          }}
                        >
                          홈페이지 정보없음
                        </a>
                      )}
                    </div>
                  </div>
                </div>
              </div>
            </CustomOverlayMap>
          )}
        {/* ----- infowindow 창 종료 ----- */}
      </>
    );
  };

  return (
    <>
      <div id="mapwrap">
        <Map // 지도를 표시할 Container
          id={`map`}
          center={{ lat: location.latitude, lng: location.longitude }}
          style={{
            // 지도의 크기
            width: "100%",
            height: "450px",
          }}
          level={maplevel} // 지도의 확대 레벨
        >
          {/* -----병원----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true} // 클러스터에 포함된 마커들의 평균 위치를 클러스터 마커 위치로 설정
            minLevel={10} // 클러스터 할 최소 지도 레벨
            minClusterSize={1}
            onClustered={() => {
              // infowindow 가 켜진 상태로 클러스터링이 발생할 때 infowindow 까지 마커로 취급하는 오류 해결
              setInfo(false);
            }}
          >
            {selectedCategory === "hospital" &&
              maplist1.map((position, index) => (
                <>
                  <EventMarkerContainer position={position} key={index} />
                </>
              ))}
          </MarkerClusterer>
          {/* -----마커 클러스터화 종료----- */}

          {/* -----약국----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true}
            minLevel={10}
            minClusterSize={1}
          >
            {selectedCategory === "pharmacy" &&
              maplist2.map((position, index) => (
                <>
                  <EventMarkerContainer position={position} key={index} />
                </>
              ))}
          </MarkerClusterer>
          {/* -----마커 클러스터화 종료----- */}

          {/* -----문예회관----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true}
            minLevel={10}
            minClusterSize={1}
          >
            {selectedCategory === "culturalCenter" &&
              maplist3.map((position, index) => (
                <EventMarkerContainer position={position} key={index} />
              ))}
          </MarkerClusterer>
          {/* -----마커 클러스터화 종료----- */}

          {/* -----미술관----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true}
            minLevel={10}
            minClusterSize={1}
          >
            {selectedCategory === "artmuseum" &&
              maplist4.map((position, index) => (
                <EventMarkerContainer position={position} key={index} />
              ))}
          </MarkerClusterer>

          {/* -----미용----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true}
            minLevel={10}
            minClusterSize={1}
          >
            {selectedCategory === "beauty" &&
              maplist5.map((position, index) => (
                <EventMarkerContainer position={position} key={index} />
              ))}
          </MarkerClusterer>

          {/* -----박물관----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true}
            minLevel={10}
            minClusterSize={1}
          >
            {selectedCategory === "museum" &&
              maplist6.map((position, index) => (
                <EventMarkerContainer position={position} key={index} />
              ))}
          </MarkerClusterer>
          {/* -----마커 클러스터화 종료----- */}

          {/* -----애완용품----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true}
            minLevel={10}
            minClusterSize={1}
          >
            {selectedCategory === "petGoods" &&
              maplist7.map((position, index) => (
                <EventMarkerContainer position={position} key={index} />
              ))}
          </MarkerClusterer>
          {/* -----마커 클러스터화 종료----- */}

          {/* -----식당----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true}
            minLevel={10}
            minClusterSize={1}
          >
            {selectedCategory === "restaurant" &&
              maplist8.map((position, index) => (
                <EventMarkerContainer position={position} key={index} />
              ))}
          </MarkerClusterer>
          {/* -----마커 클러스터화 종료----- */}

          {/* -----여행지----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true}
            minLevel={10}
            minClusterSize={1}
          >
            {selectedCategory === "travel" &&
              maplist9.map((position, index) => (
                <EventMarkerContainer position={position} key={index} />
              ))}
          </MarkerClusterer>
          {/* -----마커 클러스터화 종료----- */}

          {/* -----위탁관리----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true}
            minLevel={10}
            minClusterSize={1}
          >
            {selectedCategory === "management" &&
              maplist10.map((position, index) => (
                <EventMarkerContainer position={position} key={index} />
              ))}
          </MarkerClusterer>
          {/* -----마커 클러스터화 종료----- */}

          {/* -----카페----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true}
            minLevel={10}
            minClusterSize={1}
          >
            {selectedCategory === "cafe" &&
              maplist11.map((position, index) => (
                <EventMarkerContainer position={position} key={index} />
              ))}
          </MarkerClusterer>
          {/* -----마커 클러스터화 종료----- */}

          {/* -----펜션----- */}
          {/* -----마커 클러스터화 시작----- */}
          <MarkerClusterer
            averageCenter={true}
            minLevel={10}
            minClusterSize={1}
          >
            {selectedCategory === "pension" &&
              maplist12.map((position, index) => (
                <EventMarkerContainer position={position} key={index} />
              ))}
          </MarkerClusterer>
          {/* -----마커 클러스터화 종료----- */}
        </Map>

        {/* 지도 위에 표시될 마커 카테고리 선택 리스트 */}
        <div className="mapcategory">
          <ul>
            {/* 병원 */}
            <li
              id="hospitalMenu"
              onClick={() => setSelectedCategory("hospital")}
            >
              <span className="ico_comm ico_hospital"></span>
              병원
            </li>
            {/* 약국 */}
            <li
              id="pharmacyMenu"
              onClick={() => setSelectedCategory("pharmacy")}
            >
              <span className="ico_comm ico_pharmacy"></span>
              약국
            </li>
            {/* 문예회관 */}
            <li
              id="culturalCenterMenu"
              onClick={() => setSelectedCategory("culturalCenter")}
            >
              <span className="ico_comm ico_culturalCenter"></span>
              문예회관
            </li>
            {/* 미술관 */}
            <li
              id="artmuseumMenu"
              onClick={() => setSelectedCategory("artmuseum")}
            >
              <span className="ico_comm ico_artmuseum"></span>
              미술관
            </li>
            {/* 미용 */}
            <li id="beautyMenu" onClick={() => setSelectedCategory("beauty")}>
              <span className="ico_comm ico_beauty"></span>
              미용
            </li>
            {/* 박물관 */}
            <li id="museumMenu" onClick={() => setSelectedCategory("museum")}>
              <span className="ico_comm ico_museum"></span>
              박물관
            </li>
          </ul>
        </div>
        <div className="mapcategory2">
          <ul>
            {/* 애완용품 */}
            <li
              id="petGoodsMenu"
              onClick={() => setSelectedCategory("petGoods")}
            >
              <span className="ico_comm ico_petGoods"></span>
              애완용품
            </li>
            {/* 식당 */}
            <li
              id="restaurantMenu"
              onClick={() => setSelectedCategory("restaurant")}
            >
              <span className="ico_comm ico_restaurant"></span>
              식당
            </li>
            {/* 여행지 */}
            <li id="travelMenu" onClick={() => setSelectedCategory("travel")}>
              <span className="ico_comm ico_travel"></span>
              여행지
            </li>
            {/* 위탁관리 */}
            <li
              id="managementMenu"
              onClick={() => setSelectedCategory("management")}
            >
              <span className="ico_comm ico_management"></span>
              위탁관리
            </li>
            {/* 카페 */}
            <li id="cafeMenu" onClick={() => setSelectedCategory("cafe")}>
              <span className="ico_comm ico_cafe"></span>
              카페
            </li>
            {/* 펜션 */}
            <li id="pensionMenu" onClick={() => setSelectedCategory("pension")}>
              <span className="ico_comm ico_pension"></span>
              펜션
            </li>
          </ul>
        </div>

        {/* 지역선택 박스 */}
        <div className="mapbox">
          <ul>
            <li onClick={() => openModal()}>
              <span className="ico_comm"></span>
              지역
            </li>
          </ul>
        </div>
      </div>
      {/* 지역 선택 모달창 */}
      <MapModal
        open={modalOpen}
        close={closeModal}
        setCity={setCity}
        setCounty={setCounty}
        setLocation={setLocation}
        maplevel={maplevel}
        setMaplevel={setMaplevel}
      />
    </>
  );
};

export default Kakao;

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






