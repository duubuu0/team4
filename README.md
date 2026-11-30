// 4차 회의록 기반 MBTI 16유형별 추천 영화 데이터
const RESULTS = {
  INTJ: {
    title: "인셉션",
    poster: "images/INTJ.jpg",
    description: "복잡한 구조와 치밀한 복선, 철학적인 질문을 좋아하는 유형에게 추천합니다."
  },
  INTP: {
    title: "이미테이션 게임",
    poster: "images/INTP.jpg",
    description: "독창적인 사고와 논리, 세상의 통념을 넘어서는 천재의 이야기를 담았습니다."
  },
  ENTJ: {
    title: "더 울프 오브 월 스트리트",
    poster: "images/ENTJ.jpg",
    description: "야망과 성공 욕구, 권력의 이면을 보여주는 작품입니다."
  },
  ENTP: {
    title: "소셜 네트워크",
    poster: "images/ENTP.jpg",
    description: "기발한 발상과 도전 정신, 논쟁과 경쟁을 즐기는 사람에게 추천합니다."
  },
  INFJ: {
    title: "죽은 시인의 사회",
    poster: "images/INFJ.jpg",
    description: "삶의 의미와 신념, 자신만의 길을 찾아가는 이야기입니다."
  },
  INFP: {
    title: "작은 아씨들",
    poster: "images/INFP.jpg",
    description: "꿈과 사랑, 가족, 독립에 관한 섬세하고 따뜻한 이야기입니다."
  },
  ENFJ: {
    title: "위대한 쇼맨",
    poster: "images/ENFJ.jpg",
    description: "사람들을 하나로 모으고 꿈을 현실로 만들어 가는 열정적인 이야기입니다."
  },
  ENFP: {
    title: "에브리씽 에브리웨어 올 엣 원스",
    poster: "images/ENFP.jpg",
    description: "기발하고 자유로운 상상력 속에서 삶과 사랑의 의미를 발견합니다."
  },
  ISTJ: {
    title: "다키스트 아워",
    poster: "images/ISTJ.jpg",
    description: "위기의 순간 원칙과 책임을 지키는 지도자의 이야기입니다."
  },
  ISFJ: {
    title: "인턴",
    poster: "images/ISFJ.jpg",
    description: "배려와 성실함, 세대를 초월한 우정을 담은 따뜻한 영화입니다."
  },
  ESTJ: {
    title: "탑건: 매버릭",
    poster: "images/ESTJ.jpg",
    description: "책임감과 실력, 조직을 이끄는 리더십을 다룬 작품입니다."
  },
  ESFJ: {
    title: "월터의 상상은 현실이 된다",
    poster: "images/ESFJ.jpg",
    description: "평범한 일상에서 벗어나 새로운 세상과 사람들을 만나는 이야기입니다."
  },
  ISTP: {
    title: "드라이브",
    poster: "images/ISTP.jpg",
    description: "말보다 행동으로 보여주는 주인공과 감각적인 연출이 인상적인 영화입니다."
  },
  ISFP: {
    title: "어바웃 타임",
    poster: "images/ISFP.jpg",
    description: "일상의 아름다움과 사랑하는 사람들과 보내는 시간의 소중함을 전합니다."
  },
  ESTP: {
    title: "매드맥스: 분노의 도로",
    poster: "images/ESTP.jpg",
    description: "거침없는 속도감과 긴장감, 극한의 상황에서 펼쳐지는 행동력을 보여줍니다."
  },
  // ※ 4차 회의록에서 ESFP가 누락되어 임시로 추가한 항목입니다. 다음 회의에서 영화 변경 시 이 부분만 수정하세요.
  ESFP: {
    title: "라라랜드",
    poster: "images/ESFP.jpg",
    description: "화려한 무대와 뜨거운 열정, 지금 이 순간을 사랑하며 자유롭게 살아가는 영혼에게 추천합니다."
  }
};