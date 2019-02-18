# Mvp+Rx+retrofit

## Mvp:

MVP，即Model(模型)、View(视图)、Presenter(主持人)。MVP是从经典的MVC演变而来。把数据处理，界面显示，逻辑处理分离开来。界面和数据的所有通信都是通过P层来实现。是一个将后台任务和activities/views/fragment分离的方法，让它们独立于绝大多数跟生命周期相关的事件。

**特点：**

* 模型与视图完全分离，我们可以修改视图而不影响模型。
* 可以更高效地使用模型，因为所有的交互都发生在一个地方——Presenter内部。
* 我们可以将一个Presenter用于多个视图，而不需要改变Presenter的逻辑。这个特性非常的有用，因为视图的变化总是比模型的变化频繁。
* 如果我们把逻辑放在Presenter中，那么我们就可以脱离用户接口来测试这些逻辑。

**简单封装：**

通过基类来进行简单封装，简化使用

1.创建基类BaseView


     public interface BaseView {

       Context mContext();

     /**
      * 绑定生命周期
      *
      * @param <T>
      * @return
      */
     <T> LifecycleTransformer<T> bindToLifecycle();
     }

2.创建基类BasePresenter

   `

    public abstract class BasePresenter<V extends BaseView> {
    protected V view;
    private WeakReference<V> weakReference;

    public BasePresenter(V view) {
        weakReference = new WeakReference<>(view);
        this.view = weakReference.get();
        init();
    }

    /**
     * 解绑
     */
    public void detach() {
        view = null;
        weakReference.clear();
        weakReference = null;
    }

    protected abstract void init();
     }

   `

3.创建基类BaseActivity
    
   

    public abstract class BaseActivity<P extends BasePresenter> extends RxAppCompatActivity implements BaseView {
       protected P presenter;
       public Context mContext;
       protected Unbinder unbinder;
      @Override
       protected void onCreate(@Nullable Bundle savedInstanceState) {
           super.onCreate(savedInstanceState);
           setContentView(getLayoutId());
           mContext = this;
           unbinder= ButterKnife.bind(this);
           presenter = initPresenter();
           onCreate();
       }

     /**
      * 布局id
      *
      * @return
     */
     public abstract int getLayoutId();

     /**
      * onCreate
      */
     public abstract void onCreate();

     /**
      * presenter
      *
      * @return
      */
     public abstract P initPresenter();

     @Override
     public Context mContext() {
         return mContext;
     }

     @Override
     protected void onDestroy() {
         super.onDestroy();
         unbinder.unbind();
         if (presenter != null) {
             presenter.detach();
         }
     }}
 
 4.针对Fragment创建BaseFragment

    `

    public abstract class BaseFragment<P extends BasePresenter> extends RxFragment implements BaseView {
        protected Context mContext;
        public P presenter;
        protected View view;
        protected Unbinder unbinder;

        public BaseFragment() {
        }

        @Nullable
        @Override
        public View onCreateView(@NonNull LayoutInflater inflater, @Nullable ViewGroup container, @Nullable Bundle savedInstanceState) {
            presenter = initPresenter();
            view = inflater.inflate(getLayoutId(), container, false);
            unbinder = ButterKnife.bind(this, view);
            mContext=getActivity();
            onCreateView();
            return view;
        }

        /**
         * 布局id
         *
         * @return
         */
        public abstract int getLayoutId();

        /**
         * onCreateView
         */
        public abstract void onCreateView();

        public abstract P initPresenter();

        @Override
        public Context mContext() {
            return mContext;
        }

        @Override
        public void onDestroy() {
            super.onDestroy();
            unbinder.unbind();
        }
    }

**使用：**
   
   
1.    创建view 继承BaseView
1.    创建presenter 继承Basepresenter
1.    创建Activty继承BaseActivity 或创建Fragment 继承 BaseFragment

   在presenter中处理数据，通过view传回Activity/Fragment
   
    
