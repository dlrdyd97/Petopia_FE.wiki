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
  <summary><b>MapModal.js</b></summary>
<div markdown="1">     
  
```javascript
import React, { useState } from "react";

const Modal1 = ({
  open,
  close,
  setCity,
  setCounty,
  setLocation,
  maplevel,
  setMaplevel,
}) => {
  const [view, setView] = useState(0); // 지역선택 useState , view=0 city_name 리스트 view=1 county_name 리스트
  const [citycheck1, setCitycheck1] = useState(""); // 지역선택 로직을 위한 ustState1
  const [citycheck2, setCitycheck2] = useState([]); // 지역선택 로직을 위한 ustState2

  // 각 county_name에 해당하는 county_name 목록
  const seoul = [
    // 서울
    { region: "강남구", lat: 37.5047, lng: 127.0485 },
    { region: "강동구", lat: 37.5371, lng: 127.1318 },
    { region: "강북구", lat: 37.6373, lng: 127.0243 },
    { region: "강서구", lat: 37.5612346, lng: 126.8228132 },
    { region: "관악구", lat: 37.4815, lng: 126.9528 },
    { region: "광진구", lat: 37.5467284, lng: 127.0857543 },
    { region: "구로구", lat: 37.4944134, lng: 126.8563336 },
    { region: "금천구", lat: 37.4605655, lng: 126.9008183 },
    { region: "노원구", lat: 37.6525076, lng: 127.075042 },
    { region: "도봉구", lat: 37.6691065, lng: 127.0323527 },
    { region: "동대문구", lat: 37.5819561, lng: 127.054846 },
    { region: "동작구", lat: 37.4988794, lng: 126.9516345 },
    { region: "마포구", lat: 37.5593115, lng: 126.9082589 },
    { region: "서대문구", lat: 37.5777796, lng: 126.9390623 },
    { region: "서초구", lat: 37.4929, lng: 127.0146 },
    { region: "성동구", lat: 37.5621, lng: 127.0377 },
    { region: "성북구", lat: 37.6036, lng: 127.0246 },
    { region: "송파구", lat: 37.5056205, lng: 127.1152992 },
    { region: "양천구", lat: 37.5247402, lng: 126.8553909 },
    { region: "영등포구", lat: 37.5223245, lng: 126.9101692 },
    { region: "은평구", lat: 37.6191784, lng: 126.9270142 },
    { region: "종로구", lat: 37.5729, lng: 127.0149 },
    { region: "중구", lat: 37.5601443, lng: 126.9959649 },
    { region: "중랑구", lat: 37.5978139, lng: 127.0928927 },
  ];

  const gyeonggi = [
    // 경기
    { region: "가평군", lat: 37.8314, lng: 127.5106 },
    { region: "고양시 덕양구", lat: 37.6351, lng: 126.8326 },
    { region: "고양시 일산동구", lat: 37.6717, lng: 126.7854 },
    { region: "고양시 일산서구", lat: 37.6833, lng: 126.7565 },
    { region: "과천시", lat: 37.4338294, lng: 127.0027656 },
    { region: "광명시", lat: 37.477, lng: 126.8653 },
    { region: "광주시", lat: 37.4134, lng: 127.2615 },
    { region: "구리시", lat: 37.5967, lng: 127.1336 },
    { region: "군포시", lat: 37.3604, lng: 126.9356 },
    { region: "김포시", lat: 37.6196, lng: 126.7202 },
    { region: "남양주시", lat: 37.6625097, lng: 127.2436632 },
    { region: "동두천시", lat: 37.9048, lng: 127.0597 },
    { region: "부천시", lat: 37.5042687, lng: 126.7886531 },
    { region: "성남시 분당구", lat: 37.3793356, lng: 127.1060411 },
    { region: "성남시 수정구", lat: 37.4497, lng: 127.1444 },
    { region: "성남시 중원구", lat: 37.4316, lng: 127.1364 },
    { region: "수원시 권선구", lat: 37.2605171, lng: 126.9797665 },
    { region: "수원시 영통구", lat: 37.2750488, lng: 127.0567165 },
    { region: "수원시 장안구", lat: 37.3140058, lng: 127.0034702 },
    { region: "수원시 팔달구", lat: 37.2774643, lng: 127.0162335 },
    { region: "시흥시", lat: 37.3806, lng: 126.8032 },
    { region: "안산시 단원구", lat: 37.3215, lng: 126.8197 },
    { region: "안산시 상록구", lat: 37.3159728, lng: 126.8707713 },
    { region: "안성시", lat: 37.0075, lng: 127.2794 },
    { region: "안양시 동안구", lat: 37.4003896, lng: 126.9554961 },
    { region: "안양시 만안구", lat: 37.4009, lng: 126.9191 },
    { region: "양주시", lat: 37.818, lng: 127.0685 },
    { region: "양평군", lat: 37.4923, lng: 127.4878 },
    { region: "여주시", lat: 37.2984, lng: 127.6362 },
    { region: "연천군", lat: 38.0256, lng: 127.0671 },
    { region: "오산시", lat: 37.1496, lng: 127.0752 },
    { region: "용인시 기흥구", lat: 37.2741, lng: 127.111 },
    { region: "용인시 수지구", lat: 37.3219, lng: 127.0943 },
    { region: "용인시 처인구", lat: 37.2345, lng: 127.2011 },
    { region: "의왕시", lat: 37.3498, lng: 126.9712 },
    { region: "의정부시", lat: 37.7388, lng: 127.0486 },
    { region: "이천시", lat: 37.278, lng: 127.4469 },
    { region: "파주시", lat: 37.7585, lng: 126.777 },
    { region: "평택시", lat: 36.9927, lng: 127.1118 },
    { region: "포천시", lat: 37.8953, lng: 127.2011 },
    { region: "하남시", lat: 37.5424, lng: 127.2133 },
    { region: "화성시", lat: 37.1995, lng: 127.0957 },
  ];

  const gangwondo = [
    // 강원도
    { region: "강릉시", lat: 37.7588, lng: 128.8863 },
    { region: "고성군", lat: 38.3817, lng: 128.4664 },
    { region: "동해시", lat: 37.5216, lng: 129.1126 },
    { region: "삼척시", lat: 37.4499796, lng: 129.1654335 },
    { region: "속초시", lat: 38.2012, lng: 128.5771 },
    { region: "양구군", lat: 38.1038, lng: 127.9923 },
    { region: "양양군", lat: 38.0756, lng: 128.6191 },
    { region: "영월군", lat: 37.1839, lng: 128.4618 },
    { region: "원주시", lat: 37.3412, lng: 127.9254 },
    { region: "인제군", lat: 38.0688048, lng: 128.263324 },
    { region: "정선군", lat: 37.3807, lng: 128.6608 },
    { region: "철원군", lat: 38.1477, lng: 127.3111 },
    { region: "춘천시", lat: 37.8897796, lng: 127.7398952 },
    { region: "태백시", lat: 37.1722939, lng: 128.9800161 },
    { region: "평창군", lat: 37.556735, lng: 128.4826261 },
    { region: "홍천군", lat: 37.6919, lng: 127.8887 },
    { region: "화천군", lat: 38.1383179, lng: 127.6849292 },
    { region: "횡성군", lat: 37.492, lng: 127.9862 },
  ];

  const chungbuk = [
    // 충북
    { region: "괴산군", lat: 36.8169, lng: 127.7857 },
    { region: "단양군", lat: 36.9848, lng: 128.3655 },
    { region: "보은군", lat: 36.4896, lng: 127.7288 },
    { region: "영동군", lat: 36.1754, lng: 127.7813 },
    { region: "옥천군", lat: 36.3061, lng: 127.5715 },
    { region: "음성군", lat: 36.9403, lng: 127.6903 },
    { region: "제천시", lat: 37.1369, lng: 128.2005 },
    { region: "증평군", lat: 36.7852, lng: 127.5815 },
    { region: "진천군", lat: 36.8548, lng: 127.4361 },
    { region: "청주시 상당구", lat: 36.6239, lng: 127.5004 },
    { region: "청주시 서원구", lat: 36.6378, lng: 127.4694 },
    { region: "청주시 청원구", lat: 36.6516, lng: 127.4861 },
    { region: "청주시 흥덕구", lat: 36.6421, lng: 127.4323 },
    { region: "충주시", lat: 36.9902, lng: 127.9264 },
  ];

  const chungnam = [
    // 충남
    { region: "계룡시", lat: 36.2745, lng: 127.2509 },
    { region: "공주시", lat: 36.4688, lng: 127.1293 },
    { region: "금산군", lat: 36.1088, lng: 127.4884 },
    { region: "논산시", lat: 36.2033, lng: 127.0877 },
    { region: "당진시", lat: 36.8897, lng: 126.6458 },
    { region: "보령시", lat: 36.3484, lng: 126.6043 },
    { region: "부여군", lat: 36.2759, lng: 126.9095 },
    { region: "서산시", lat: 36.7848, lng: 126.4499 },
    { region: "서천군", lat: 36.0803, lng: 126.6914 },
    { region: "아산시", lat: 36.7884, lng: 127.0008 },
    { region: "예산군", lat: 36.681, lng: 126.8453 },
    { region: "천안시 동남구", lat: 36.8071, lng: 127.1505 },
    { region: "천안시 서북구", lat: 36.8238, lng: 127.1259 },
    { region: "청양군", lat: 36.451, lng: 126.8023 },
    { region: "태안군", lat: 36.7498, lng: 126.3005 },
    { region: "홍성군", lat: 36.6014, lng: 126.6615 },
  ];

  const gyeongbuk = [
    // 경북
    { region: "경산시", lat: 35.8252, lng: 128.74 },
    { region: "경주시", lat: 35.8561, lng: 129.2251 },
    { region: "고령군", lat: 35.7269, lng: 128.2652 },
    { region: "구미시", lat: 36.1182, lng: 128.3444 },
    { region: "군위군", lat: 36.2409, lng: 128.571 },
    { region: "김천시", lat: 36.1399, lng: 128.1151 },
    { region: "문경시", lat: 36.5866, lng: 128.1874 },
    { region: "봉화군", lat: 36.8927, lng: 128.733 },
    { region: "상주시", lat: 36.4114, lng: 128.1593 },
    { region: "성주군", lat: 35.9191, lng: 128.2854 },
    { region: "안동시", lat: 36.568, lng: 128.73 },
    { region: "영덕군", lat: 36.4147, lng: 129.3664 },
    { region: "영양군", lat: 36.6662, lng: 129.1132 },
    { region: "영주시", lat: 36.8066, lng: 128.6237 },
    { region: "영천시", lat: 35.9729, lng: 128.9381 },
    { region: "예천군", lat: 36.648, lng: 128.4389 },
    { region: "울릉군", lat: 37.4845, lng: 130.9051 },
    { region: "울진군", lat: 36.9937, lng: 129.4018 },
    { region: "의성군", lat: 36.353, lng: 128.6978 },
    { region: "청도군", lat: 35.6474, lng: 128.7358 },
    { region: "칠곡군", lat: 35.9967, lng: 128.4017 },
    { region: "포항시 남구", lat: 35.9682, lng: 129.4103 },
    { region: "포항시 북구", lat: 36.0792, lng: 129.3803 },
  ];

  const gyeongnam = [
    // 경남
    { region: "거제시", lat: 34.8812, lng: 128.6225 },
    { region: "거창군", lat: 35.6872, lng: 127.9096 },
    { region: "고성군", lat: 34.9732, lng: 128.3224 },
    { region: "김해시", lat: 35.2288, lng: 128.8897 },
    { region: "남해군", lat: 34.8381, lng: 127.8929 },
    { region: "밀양시", lat: 35.5022, lng: 128.7467 },
    { region: "사천시", lat: 35.0786, lng: 128.0853 },
    { region: "산청군", lat: 35.4149, lng: 127.8748 },
    { region: "양산시", lat: 35.3378, lng: 129.0364 },
    { region: "의령군", lat: 35.3207, lng: 128.2619 },
    { region: "진주시", lat: 35.1801, lng: 128.109 },
    { region: "창녕군", lat: 35.5435, lng: 128.4922 },
    { region: "창원시 마산합포구", lat: 35.1966, lng: 128.5666 },
    { region: "창원시 마산회원구", lat: 35.2201, lng: 128.5797 },
    { region: "창원시 성산구", lat: 35.2017, lng: 128.7043 },
    { region: "창원시 의창구", lat: 35.2582, lng: 128.6232 },
    { region: "창원시 진해구", lat: 35.1348, lng: 128.7095 },
    { region: "통영시", lat: 34.8548, lng: 128.4334 },
    { region: "하동군", lat: 35.0677, lng: 127.75 },
    { region: "함안군", lat: 35.2736, lng: 128.4076 },
    { region: "함양군", lat: 35.52, lng: 127.7258 },
  ];

  const jeonbuk = [
    // 전북
    { region: "고창군", lat: 35.4353, lng: 126.702 },
    { region: "군산시", lat: 35.9698, lng: 126.7363 },
    { region: "김제시", lat: 35.8038, lng: 126.881 },
    { region: "남원시", lat: 35.4159, lng: 127.3912 },
    { region: "무주군", lat: 36.007, lng: 127.6615 },
    { region: "부안군", lat: 35.7316, lng: 126.7339 },
    { region: "순창군", lat: 35.3752, lng: 127.1377 },
    { region: "완주군", lat: 35.9015, lng: 127.1588 },
    { region: "익산시", lat: 35.9486, lng: 126.9575 },
    { region: "임실군", lat: 35.6168, lng: 127.2865 },
    { region: "장수군", lat: 35.648, lng: 127.5203 },
    { region: "전주시 덕진구", lat: 35.829, lng: 127.1341 },
    { region: "전주시 완산구", lat: 35.8125, lng: 127.1197 },
    { region: "정읍시", lat: 35.5693, lng: 126.8553 },
    { region: "진안군", lat: 35.7918, lng: 127.4249 },
  ];

  const jeonnam = [
    // 전남
    { region: "강진군", lat: 34.6417, lng: 126.7682 },
    { region: "고흥군", lat: 34.6047, lng: 127.2775 },
    { region: "곡성군", lat: 35.2816, lng: 127.2925 },
    { region: "광양시", lat: 34.9397, lng: 127.6964 },
    { region: "구례군", lat: 35.2034, lng: 127.4633 },
    { region: "나주시", lat: 35.0162, lng: 126.7121 },
    { region: "담양군", lat: 35.3214, lng: 126.9875 },
    { region: "목포시", lat: 34.8114, lng: 126.3934 },
    { region: "무안군", lat: 34.9906, lng: 126.4808 },
    { region: "보성군", lat: 34.7701, lng: 127.0807 },
    { region: "순천시", lat: 34.9487, lng: 127.4894 },
    { region: "신안군", lat: 34.834, lng: 126.3515 },
    { region: "여수시", lat: 34.7598, lng: 127.662 },
    { region: "영광군", lat: 35.2764, lng: 126.5121 },
    { region: "영암군", lat: 34.7999, lng: 126.6972 },
    { region: "완도군", lat: 34.3116, lng: 126.7556 },
    { region: "장성군", lat: 35.3022, lng: 126.7839 },
    { region: "장흥군", lat: 34.681, lng: 126.9095 },
    { region: "진도군", lat: 34.4833, lng: 126.2654 },
    { region: "함평군", lat: 35.0655, lng: 126.5168 },
    { region: "해남군", lat: 34.573, lng: 126.6003 },
    { region: "화순군", lat: 35.0641, lng: 126.987 },
  ];

  const daegu = [
    // 대구
    { region: "남구", lat: 35.8459, lng: 128.598 },
    { region: "달서구", lat: 35.8301, lng: 128.533 },
    { region: "달성군", lat: 35.7747, lng: 128.4308 },
    { region: "동구", lat: 35.8868, lng: 128.6348 },
    { region: "북구", lat: 35.8862, lng: 128.583 },
    { region: "서구", lat: 35.8715, lng: 128.559 },
    { region: "수성구", lat: 35.8586, lng: 128.6322 },
    { region: "중구", lat: 35.8691, lng: 128.6064 },
  ];

  const busan = [
    // 부산
    { region: "강서구", lat: 35.1035, lng: 128.9221 },
    { region: "금정구", lat: 35.2434, lng: 129.0919 },
    { region: "기장군", lat: 35.244, lng: 129.221 },
    { region: "남구", lat: 35.137, lng: 129.0847 },
    { region: "동구", lat: 35.1296, lng: 129.0451 },
    { region: "동래구", lat: 35.2027, lng: 129.0913 },
    { region: "부산진구", lat: 35.1653, lng: 129.0433 },
    { region: "북구", lat: 35.2416, lng: 129.0127 },
    { region: "사상구", lat: 35.1528, lng: 128.9907 },
    { region: "사하구", lat: 35.1052, lng: 128.9735 },
    { region: "서구", lat: 35.1006, lng: 129.0242 },
    { region: "수영구", lat: 35.1553, lng: 129.1165 },
    { region: "연제구", lat: 35.1971, lng: 129.0821 },
    { region: "영도구", lat: 35.0911, lng: 129.0663 },
    { region: "중구", lat: 35.1063, lng: 129.0324 },
    { region: "해운대구", lat: 35.1636, lng: 129.1641 },
  ];

  // 울산
  const ulsan = [
    { region: "남구", lat: 35.544, lng: 129.3307 },
    { region: "동구", lat: 35.5041, lng: 129.4181 },
    { region: "북구", lat: 35.5837, lng: 129.3624 },
    { region: "울주군", lat: 35.5673, lng: 129.1211 },
    { region: "중구", lat: 35.5687, lng: 129.3328 },
  ];

  // 대전
  const daejeon = [
    { region: "대덕구", lat: 36.3657, lng: 127.4271 },
    { region: "동구", lat: 36.3409, lng: 127.4468 },
    { region: "서구", lat: 36.3546, lng: 127.3854 },
    { region: "유성구", lat: 36.3621, lng: 127.3436 },
    { region: "중구", lat: 36.3253, lng: 127.4213 },
  ];

  // 광주
  const gwangju = [
    { region: "광산구", lat: 35.1424, lng: 126.7927 },
    { region: "남구", lat: 35.1328, lng: 126.9025 },
    { region: "동구", lat: 35.1453, lng: 126.9231 },
    { region: "북구", lat: 35.18, lng: 126.9119 },
    { region: "서구", lat: 35.1515, lng: 126.8755 },
  ];

  // 인천
  const incheon = [
    { region: "강화군", lat: 37.7465, lng: 126.4871 },
    { region: "계양구", lat: 37.5399, lng: 126.7379 },
    { region: "남동구", lat: 37.4576, lng: 126.7216 },
    { region: "동구", lat: 37.4737, lng: 126.6432 },
    { region: "미추홀구", lat: 37.4635, lng: 126.6506 },
    { region: "부평구", lat: 37.507, lng: 126.7221 },
    { region: "서구", lat: 37.5446, lng: 126.6734 },
    { region: "연수구", lat: 37.4098, lng: 126.6722 },
    { region: "옹진군", lat: 37.448, lng: 126.6375 },
    { region: "중구", lat: 37.4735, lng: 126.6219 },
  ];

  // 제주
  const jeju = [
    { region: "서귀포시", lat: 33.2556, lng: 126.5623 },
    { region: "제주시", lat: 33.499, lng: 126.5312 },
  ];

  return (
    // 모달이 열릴때 openModal 클래스가 생성된다.
    <div className={open ? "openModal mapmodal" : "mapmodal"}>
      {open ? (
        <div className="mapModalContainer">
          <div className="mapModalHeader">
            <b>&nbsp; &nbsp;&nbsp;&nbsp; &nbsp;&nbsp;지역선택</b>
            <button
              className="mapModalBtn1"
              onClick={() => {
                setView(0); // city_name을 선택하고 나가기 후 지역선택하면 county_name 부터 나오는 현상 해결
                close();
              }}
            >
              &times;
            </button>
          </div>
          <div className="mapModalMain">
            {view === 0 && (
              <ul className="mapModalList">
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("서울특별시");
                    setCitycheck2(seoul);
                  }}
                >
                  서울특별시
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("경기도");
                    setCitycheck2(gyeonggi);
                  }}
                >
                  경기도
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("강원도");
                    setCitycheck2(gangwondo);
                  }}
                >
                  강원도
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("충청북도");
                    setCitycheck2(chungbuk);
                  }}
                >
                  충청북도
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("충청남도");
                    setCitycheck2(chungnam);
                  }}
                >
                  충청남도
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("경상북도");
                    setCitycheck2(gyeongbuk);
                  }}
                >
                  경상북도
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("경상남도");
                    setCitycheck2(gyeongnam);
                  }}
                >
                  경상남도
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("전라북도");
                    setCitycheck2(jeonbuk);
                  }}
                >
                  전라북도
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("전라남도");
                    setCitycheck2(jeonnam);
                  }}
                >
                  전라남도
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("광주광역시");
                    setCitycheck2(gwangju);
                  }}
                >
                  광주광역시
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("대구광역시");
                    setCitycheck2(daegu);
                  }}
                >
                  대구광역시
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("대전광역시");
                    setCitycheck2(daejeon);
                  }}
                >
                  대전광역시
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("부산광역시");
                    setCitycheck2(busan);
                  }}
                >
                  부산광역시
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("울산광역시");
                    setCitycheck2(ulsan);
                  }}
                >
                  울산광역시
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("인천광역시");
                    setCitycheck2(incheon);
                  }}
                >
                  인천광역시
                </li>
                <li
                  onClick={() => {
                    setView(1);
                    setCitycheck1("제주특별자치도");
                    setCitycheck2(jeju);
                  }}
                >
                  제주특별자치도
                </li>
                <li
                  onClick={() => {
                    setCity("세종특별자치시");
                    setLocation({
                      latitude: 36.485,
                      longitude: 127.2673,
                    });
                    setCounty("");
                    close();
                  }}
                >
                  세종특별자치시
                </li>
              </ul>
            )}
            {view === 1 && (
              <ul className="mapModalList">
                {citycheck2.map((a, i) => (
                  <li
                    key={i}
                    onClick={() => {
                      setView(0);
                      setCity(citycheck1);
                      setCounty(a.region);
                      if (maplevel === 6) {
                        setMaplevel(7);
                      } else {
                        setMaplevel(6);
                      }
                      setLocation({
                        latitude: a.lat,
                        longitude: a.lng,
                      });
                      close();
                    }}
                  >
                    {citycheck2[i].region}
                  </li>
                ))}
              </ul>
            )}
          </div>
          <div className="mapModalFooter">
            <button
              className="mapModalBtn2"
              onClick={() => {
                setView(0);
                close();
              }}
            >
              닫기
            </button>
          </div>
        </div>
      ) : null}
    </div>
  );
};

export default Modal1;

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






