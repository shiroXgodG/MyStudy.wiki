`
`import axios from 'axios';

//텍스트 자르기
export default {
    data(){
        return{
            perPage: 5,
            currentPage: 1,
            quizpacks:[]
        }
    },
    /*
    
    computed: {
      rows() {
        return this.quizpacks.length
      }
    },
    */
   methods:{
        caution:function(){
            alert('아직 퀴즈를 출제할 수 없습니다!')
        },
        textLengthOverCut:function(txt, len, lastTxt) {
        if (len == "" || len == null) { // 기본값
            len = 20;
        }
        if (lastTxt == "" || lastTxt == null) { // 기본값
            lastTxt = "...";
        }
        if (txt.length > len) {
            txt = txt.substr(0, len) + lastTxt;
        }
        return txt;
        }
    },
    mounted(){
        axios.get('http://127.0.0.1:5000/dummy/quiz')
        .then(response=>(this.quizpacks = response.data)
        )
    },
    rows() {
        return this.quizpacks.length
    }`


`