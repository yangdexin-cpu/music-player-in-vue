<template>
  <div>
    <back-header title="听书" color="red"/>
    <section class="left-right-padding-box audio-book-container">
      <section class="category-section" v-if="!selectedCategory">
        <div class="category-item" @click="selectCategory('comic')">
          <div class="category-icon comic">
            <i class="iconfont icon-paihangbang"></i>
          </div>
          <h3 class="category-title">国漫巅峰</h3>
        </div>
        <div class="category-item" @click="selectCategory('children')">
          <div class="category-icon children">
            <i class="iconfont icon-aixin1"></i>
          </div>
          <h3 class="category-title">儿童专区</h3>
        </div>
        <div class="category-item" @click="selectCategory('mystery')">
          <div class="category-icon mystery">
            <i class="iconfont icon-sousuo"></i>
          </div>
          <h3 class="category-title">悬疑佳作</h3>
        </div>
      </section>

      <section class="book-list-section" v-else>
        <div class="back-to-category" @click="selectedCategory = null">
          <i class="iconfont icon-flow"></i>
          <span>返回分类</span>
        </div>
        <h2 class="section-title">{{ getCategoryTitle() }}</h2>
        <ul class="book-list">
          <li v-for="(book, index) in getBooksByCategory()" :key="index" class="book-item">
            <div class="book-cover">
              <img :src="book.cover" :alt="book.title" class="cover-img">
              <div class="book-cover-mask">
                <i class="iconfont icon-bofang"></i>
              </div>
            </div>
            <h4 class="book-title">{{ book.title }}</h4>
            <p class="book-author">{{ book.author }}</p>
            <p class="book-desc">{{ book.description }}</p>
          </li>
        </ul>
      </section>
    </section>
  </div>
</template>

<script>
import BackHeader from '../../components/BackHeader.vue';

export default {
  data() {
    return {
      selectedCategory: null,
      books: {
        comic: [
          {
            title: '斗罗大陆',
            author: '唐家三少',
            description: '讲述了唐门外门弟子唐三穿越到斗罗大陆，在这片武魂的世界再铸唐门的辉煌。',
            cover: 'https://img.zcool.cn/community/01347a5d1c2f3aa801211f518f6361.png',
          },
          {
            title: '斗破苍穹',
            author: '天蚕土豆',
            description: '讲述了天才少年萧炎在创造了家族空前绝后的修炼纪录后突然成了废人。',
            cover: 'https://img.zcool.cn/community/01257a5d1c2f3aa801211f517d9f09.png',
          },
          {
            title: '完美世界',
            author: '辰东',
            description: '一粒尘可填海，一根草斩尽日月星辰，弹指间星河都为之破灭。',
            cover: 'https://img.zcool.cn/community/01607a5d1c2f3aa801205519880142.png',
          },
        ],
        children: [
          {
            title: '安徒生童话',
            author: '安徒生',
            description: '世界儿童文学宝库中的瑰宝，陪伴了一代又一代孩子的成长。',
            cover: 'https://img.zcool.cn/community/01f8705d1c2f3aa801211f51f6c50a.png',
          },
          {
            title: '格林童话',
            author: '格林兄弟',
            description: '充满魔幻色彩的经典童话故事，为孩子们打开想象的大门。',
            cover: 'https://img.zcool.cn/community/01d07a5d1c2f3aa80120664b3873a7.png',
          },
          {
            title: '一千零一夜',
            author: '民间故事',
            description: '古代阿拉伯民间故事集，被誉为世界民间文学史上最壮丽的一座纪念碑。',
            cover: 'https://img.zcool.cn/community/01c07a5d1c2f3aa801211f51f4c525.png',
          },
        ],
        mystery: [
          {
            title: '福尔摩斯探案集',
            author: '柯南·道尔',
            description: '英国作家柯南·道尔创作的系列侦探小说，塑造了天才侦探福尔摩斯。',
            cover: 'https://img.zcool.cn/community/01507a5d1c2f3aa8012055199054d8.png',
          },
          {
            title: '东方快车谋杀案',
            author: '阿加莎·克里斯蒂',
            description: '波洛侦探在东方快车上调查一起离奇谋杀案的经典推理小说。',
            cover: 'https://img.zcool.cn/community/01307a5d1c2f3aa801211f51b7e52c.png',
          },
          {
            title: '白夜行',
            author: '东野圭吾',
            description: '东野圭吾的悬疑代表作，讲述了一桩跨越十九年的离奇命案。',
            cover: 'https://img.zcool.cn/community/01107a5d1c2f3aa801205519737531.png',
          },
        ],
      },
    };
  },
  components: {
    BackHeader,
  },
  methods: {
    selectCategory(category) {
      this.selectedCategory = category;
    },
    getCategoryTitle() {
      const titles = {
        comic: '国漫巅峰',
        children: '儿童专区',
        mystery: '悬疑佳作',
      };
      return titles[this.selectedCategory] || '';
    },
    getBooksByCategory() {
      return this.books[this.selectedCategory] || [];
    },
  },
};
</script>

<style scoped lang="less">
.audio-book-container {
  padding-top: 0.54rem;
}

.category-section {
  display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  margin-top: 0.15rem;

  .category-item {
    width: 32%;
    text-align: center;
    padding: 0.2rem 0;
    background: #fff;
    border-radius: 0.08rem;
    box-shadow: 0 0.02rem 0.1rem rgba(0, 0, 0, 0.08);
    margin-bottom: 0.12rem;

    .category-icon {
      width: 0.6rem;
      height: 0.6rem;
      border-radius: 50%;
      margin: 0 auto 0.1rem;
      display: flex;
      align-items: center;
      justify-content: center;

      i {
        font-size: 0.28rem;
        color: #fff;
      }

      &.comic {
        background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
      }

      &.children {
        background: linear-gradient(135deg, #f093fb 0%, #f5576c 100%);
      }

      &.mystery {
        background: linear-gradient(135deg, #4facfe 0%, #00f2fe 100%);
      }
    }

    .category-title {
      font-size: 0.14rem;
      color: #333;
      font-weight: 500;
    }
  }
}

.book-list-section {
  margin-top: 0.15rem;

  .back-to-category {
    display: flex;
    align-items: center;
    padding: 0.1rem 0;
    margin-bottom: 0.1rem;
    font-size: 0.14rem;
    color: #d44439;

    i {
      font-size: 0.16rem;
      margin-right: 0.05rem;
    }
  }

  .section-title {
    font-size: 0.18rem;
    font-weight: 500;
    margin-bottom: 0.15rem;
    color: #333;
  }

  .book-list {
    display: flex;
    flex-wrap: wrap;
    justify-content: space-between;

    .book-item {
      width: 100%;
      background: #fff;
      border-radius: 0.08rem;
      padding: 0.12rem;
      margin-bottom: 0.12rem;
      box-shadow: 0 0.01rem 0.08rem rgba(0, 0, 0, 0.06);
      display: flex;

      .book-cover {
        position: relative;
        width: 0.8rem;
        height: 1rem;
        flex-shrink: 0;
        margin-right: 0.12rem;
        border-radius: 0.04rem;
        overflow: hidden;

        .cover-img {
          width: 100%;
          height: 100%;
          object-fit: cover;
        }

        .book-cover-mask {
          position: absolute;
          left: 0;
          top: 0;
          width: 100%;
          height: 100%;
          background: rgba(0, 0, 0, 0.3);
          display: flex;
          align-items: center;
          justify-content: center;
          opacity: 0;
          transition: opacity 0.3s;

          i {
            color: #fff;
            font-size: 0.3rem;
          }
        }

        &:hover .book-cover-mask {
          opacity: 1;
        }
      }

      .book-title {
        font-size: 0.16rem;
        font-weight: 500;
        color: #333;
        margin-bottom: 0.05rem;
        line-height: 1.4;
      }

      .book-author {
        font-size: 0.12rem;
        color: #999;
        margin-bottom: 0.05rem;
      }

      .book-desc {
        font-size: 0.12rem;
        color: #666;
        line-height: 1.6;
        overflow: hidden;
        text-overflow: ellipsis;
        display: -webkit-box;
        -webkit-line-clamp: 2;
        -webkit-box-orient: vertical;
      }
    }
  }
}
</style>
