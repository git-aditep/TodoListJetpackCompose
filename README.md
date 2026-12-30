Free Source code<br>
TodoList Android app using Kotlin Jetpack Compose<br><br>

STEP 1 - เริ่มต้นที่ไฟล์ MainActivity.kt<br>

Jetpack Compose คือชุดเครื่องมือสร้างหน้าตาแอป (UI toolkit) ยุคใหม่ของ Google <br>
สำหรับพัฒนาแอป Android แบบเนทีฟด้วยภาษา Kotlin แทนการแยกเขียนเลย์เอาต์ด้วย XML <br>
และคอยเรียกอัปเดต View ทีละจุดแบบเดิม<br>

สรุปง่ายๆคือใช้ภาษา Kotlin เพียงภาษาเดียวในการพัฒนาแอพ Android<br><br>

พื้นฐานของ Jetpack Compose คือ Composable Function (ฟังก์ชั่นที่ทำหน้าที่สร้าง UI)<br>
ตัวอย่าง Composable Function (ฟังก์ชั่นที่มี @Composable อยู่ด้านบน)<br>

CODE :

     /**
     * Composable สำหรับโครงสร้าง Scaffold และการจัดการ Navigation
     */
    @Composable
    private fun TodoAppContent(viewModel: TaskViewModel) {
        Scaffold(
            modifier = Modifier
                .fillMaxSize()
                .background(MaterialTheme.colorScheme.surface)
                .padding(10.dp)
        ) { innerPadding ->
            Box(modifier = Modifier.padding(innerPadding)) {
                ToDoListScreen(
                    viewModel = viewModel,
                    onAddTask = { navigateToAddTask() },
                    onTaskClick = { task -> navigateToTaskDetail(task.id, task.title) },
                    onRefresh = { refreshActivity() }
                )
            }
            Log.d("MainActivity", "Padding: $innerPadding")
        }
    }

มี Parameters ส่งเข้าไปใน ToDoListScreen ทั้งหมด 4 Parameters ตามโค้ดด้านบน<br>
ส่วน Scaffold ใน Jetpack Compose คือ Composable <br>
ที่ทำหน้าที่เป็นโครงสร้างหลักของหน้าจอตามหลัก Material Design<br> 
เพื่อจัดวางองค์ประกอบ UI ที่ใช้บ่อยให้เข้าที่เข้าทางโดยอัตโนมัติ<br>

อธิบาย :
ToDoListScreen( /* ตรงนี้คือ Configuration (พารามิเตอร์/อาร์กิวเมนต์) */ ) <br>
{ /* ตรงนี้คือ Content (เนื้อหาที่ต้องการให้แสดงใน Scaffold) */ }<br>

อธิบาย :
วงเล็บ (): เหมือนการ "ตั้งค่า" (เช่น บอกว่า Scaffold นี้จะเอาสีอะไร, จะใช้ Modifier อะไร)<br>
ปีกกา {}: เหมือนการ "วางวัตถุ" (เช่น บอกว่าในหน้า Scaffold นี้ จะมี Box อยู่ข้างในนะ <br>
มีรายการ To-Do List อยู่ข้างในนะ (ToDoListScreen) )<br>

Link : https://github.com/git-aditep/TodoListJetpackCompose/blob/master/app/src/main/java/com/example/todolistjetpackcompose/MainActivity.kt


STEP 2 - ToDoListScreen.kt

จากโค้ด MainActivity.kt ที่ผ่านมาเราจะเห็นว่ามีการวาง ToDoListScreen() ไว้<br>
แสดงให้เห็นว่า MainActivity.kt มี Screen ชื่อว่า ToDoListScreen<br>
ภายใน Screen จะรับคลาส viewModel เข้ามาใช้งาน<br>
และยังมี Callback Functions ให้ใช้งานอีกด้วย<br>

CODE : 

fun ToDoListScreen(<br>
    viewModel: TaskViewModel,<br>
    onAddTask: () -> Unit,       // Callback เมื่อกดปุ่มเพิ่มงาน<br>
    onTaskClick: (Task) -> Unit, // Callback เมื่อคลิกที่รายการงานเพื่อดูรายละเอียด<br>
    onRefresh: () -> Unit        // Callback เมื่อทำการ Refresh หน้าจอ<br>
)<br>

// --- State Management ---<br>
val tasks by viewModel.tasks.collectAsState()                    // รายการงานทั้งหมด<br>
val completedCount by viewModel.completedCount.collectAsState()  // จำนวนงานที่เสร็จแล้ว<br>
val isDarkMode by viewModel.isDarkMode.collectAsState()          // สถานะ Dark Mode<br>
var selectedFilter by remember { mutableStateOf("All") }         // ตัวกรองหมวดหมู่ที่เลือก<br>

ตัวอย่างโค้ดในโปรเจคมีการเรียกใช้งานฟังก์ชั่นภายใน viewModel ดังนี้ : <br><br>

viewModel.updateTaskStatus(id, checked) // สำหรับอัพเดท status ของงานที่จดไว้<br><br>


Link : https://github.com/git-aditep/TodoListJetpackCompose/blob/master/app/src/main/java/com/example/todolistjetpackcompose/ui/screens/ToDoListScreen.kt


STEP 3 - TaskViewModel.kt ( include DB & State )

ภายใน Viewmodel จะมีการเก็บ State จากที่อยู่ในฝั่ง Screen ดังนี้ : 

SCREEN : <br>
val tasks by viewModel.tasks.collectAsState() // รายการงานทั้งหมด

ยกตัวอย่างฟังก์ชั่นอื่นๆเช่น : updateIsCompleted() เป็นฟังก์ชั่นที่อยู่ภายใน ViewModel<br>
หลังจากนั้นคือการดึง Task งานทั้งหมดมาแสดงเมื่อ init หรือคลาส ViewModel ถูกสร้างขึ้น<br>
เริ่มต้นอธิบาย ViewModel ด้วย<br>

VIEW MODEL : ตัวแปรของคลาส

private var _tasks = MutableStateFlow<List<Task>>(emptyList())
val tasks: StateFlow<List<Task>> = _tasks.asStateFlow()

ฟังก์ชั่น init ของ ViewModel ที่ทำหน้าที่ดึงข้อมูลเริ่มต้นออกมาแสดง<br>
( init คือฟังก์ชั่นที่ทำงานอันดับแรกใน ViewModel )

/**<br>
* อัปเดตสถานะการเสร็จสิ้นของงาน<br>
*/<br><br>

init {<br>
     viewModelScope.launch {<br>
          try {<br>
               db.taskDao().selectAllTasks()<br>
               .asFlow()<br>
                    .collect { result -><br>
                      _tasks.value = result<br>
                    }<br>
               } catch (e: Exception) {<br>
               Log.e("TAG", e.message.toString())<br>
          }<br>
     }<br>
}<br><br>

Link : https://github.com/git-aditep/TodoListJetpackCompose/blob/master/app/src/main/java/com/example/todolistjetpackcompose/viewModel/TaskViewModel.kt

STEP 4 - RoomDatabase ( AppDatabase.kt, Task.kt, TaskDao.kt )

AppDatabase.kt : เก็บฟังก์ชั่นที่ใช้สำหรับเรียกครั้งแรกใช้ใน init ของ ViewModel<br>
Task.kt : ข้อมูล<br>
TaskDao : สำหรับทำการ CRUD กับ Room Database (ฐานข้อมูลของแอพนั้นๆในมือถือ Android) <br><br>

ภาพรวมของการไหลของข้อมูลในแอพ :<br>
Activity --> Screen --> ViewModel --> Database --> ViewModel --> Screen <br><br>

Link : https://github.com/git-aditep/TodoListJetpackCompose/tree/master/app/src/main/java/com/example/todolistjetpackcompose/roomDatabase
