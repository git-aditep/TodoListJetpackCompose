Free Source code
TodoList Android app using Kotlin Jetpack Compose


STEP 1 - เริ่มต้นที่ไฟล์ MainActivity.kt

Jetpack Compose คือชุดเครื่องมือสร้างหน้าตาแอป (UI toolkit) ยุคใหม่ของ Google 
สำหรับพัฒนาแอป Android แบบเนทีฟด้วยภาษา Kotlin แทนการแยกเขียนเลย์เอาต์ด้วย XML 
และคอยเรียกอัปเดต View ทีละจุดแบบเดิม

สรุปง่ายๆคือใช้ภาษา Kotlin เพียงภาษาเดียวในการพัฒนาแอพ Android

พื้นฐานของ Jetpack Compose คือ Composable Function (ฟังก์ชั่นที่ทำหน้าที่สร้าง UI)
ตัวอย่าง Composable Function (ฟังก์ชั่นที่มี @Composable อยู่ด้านบน)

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

มี Parameters ส่งเข้าไปใน ToDoListScreen ทั้งหมด 4 Parameters ตามโค้ดด้านบน
ส่วน Scaffold ใน Jetpack Compose คือ Composable 
ที่ทำหน้าที่เป็นโครงสร้างหลักของหน้าจอตามหลัก Material Design 
เพื่อจัดวางองค์ประกอบ UI ที่ใช้บ่อยให้เข้าที่เข้าทางโดยอัตโนมัติ

อธิบาย :
ToDoListScreen( /* ตรงนี้คือ Configuration (พารามิเตอร์/อาร์กิวเมนต์) */ ) 
{ /* ตรงนี้คือ Content (เนื้อหาที่ต้องการให้แสดงใน Scaffold) */ }

อธิบาย :
วงเล็บ (): เหมือนการ "ตั้งค่า" (เช่น บอกว่า Scaffold นี้จะเอาสีอะไร, จะใช้ Modifier อะไร)
ปีกกา {}: เหมือนการ "วางวัตถุ" (เช่น บอกว่าในหน้า Scaffold นี้ จะมี Box อยู่ข้างในนะ 
มีรายการ To-Do List อยู่ข้างในนะ (ToDoListScreen) )

Link : https://github.com/git-aditep/TodoListJetpackCompose/blob/master/app/src/main/java/com/example/todolistjetpackcompose/MainActivity.kt


STEP 2 - ToDoListScreen.kt

จากโค้ด MainActivity.kt ที่ผ่านมาเราจะเห็นว่ามีการวาง ToDoListScreen() ไว้
แสดงให้เห็นว่า MainActivity.kt มี Screen ชื่อว่า ToDoListScreen
ภายใน Screen จะรับคลาส viewModel เข้ามาใช้งาน 
และยังมี Callback Functions ให้ใช้งานอีกด้วย

CODE : 

fun ToDoListScreen(
    viewModel: TaskViewModel,
    onAddTask: () -> Unit,       // Callback เมื่อกดปุ่มเพิ่มงาน
    onTaskClick: (Task) -> Unit, // Callback เมื่อคลิกที่รายการงานเพื่อดูรายละเอียด
    onRefresh: () -> Unit        // Callback เมื่อทำการ Refresh หน้าจอ
)

// --- State Management ---
val tasks by viewModel.tasks.collectAsState()                    // รายการงานทั้งหมด
val completedCount by viewModel.completedCount.collectAsState()  // จำนวนงานที่เสร็จแล้ว
val isDarkMode by viewModel.isDarkMode.collectAsState()          // สถานะ Dark Mode
var selectedFilter by remember { mutableStateOf("All") }         // ตัวกรองหมวดหมู่ที่เลือก

ตัวอย่างโค้ดในโปรเจคมีการเรียกใช้งานฟังก์ชั่นภายใน viewModel ดังนี้ : 

viewModel.updateTaskStatus(id, checked) // สำหรับอัพเดท status ของงานที่จดไว้


Link : https://github.com/git-aditep/TodoListJetpackCompose/blob/master/app/src/main/java/com/example/todolistjetpackcompose/ui/screens/ToDoListScreen.kt


STEP 3 - TaskViewModel.kt ( include DB & State )

ภายใน Viewmodel จะมีการเก็บ State จากที่อยู่ในฝั่ง Screen ดังนี้ : 

SCREEN : 
val tasks by viewModel.tasks.collectAsState() // รายการงานทั้งหมด

ยกตัวอย่างฟังก์ชั่นอื่นๆเช่น : updateIsCompleted() เป็นฟังก์ชั่นที่อยู่ภายใน ViewModel
หลังจากนั้นคือการดึง Task งานทั้งหมดมาแสดงเมื่อ init หรือคลาส ViewModel ถูกสร้างขึ้น
เริ่มต้นอธิบาย ViewModel ด้วย

VIEW MODEL : ตัวแปรของคลาส

private var _tasks = MutableStateFlow<List<Task>>(emptyList())
val tasks: StateFlow<List<Task>> = _tasks.asStateFlow()

ฟังก์ชั่น init ของ ViewModel ที่ทำหน้าที่ดึงข้อมูลเริ่มต้นออกมาแสดง
( init คือฟังก์ชั่นที่ทำงานอันดับแรกใน ViewModel )

/**
* อัปเดตสถานะการเสร็จสิ้นของงาน
*/

init {
   viewModelScope.launch {
      try {
         db.taskDao().selectAllTasks()
         .asFlow()
         .collect { result ->
            _tasks.value = result
         }
      } catch (e: Exception) {
         Log.e("TAG", e.message.toString())
      }
   }
}

Link : https://github.com/git-aditep/TodoListJetpackCompose/blob/master/app/src/main/java/com/example/todolistjetpackcompose/viewModel/TaskViewModel.kt

STEP 4 - RoomDatabase ( AppDatabase.kt, Task.kt, TaskDao.kt )

AppDatabase.kt : เก็บฟังก์ชั่นที่ใช้สำหรับเรียกครั้งแรกใช้ใน init ของ ViewModel
Task.kt : ข้อมูล
TaskDao : สำหรับทำการ CRUD กับ Room Database (ฐานข้อมูลของแอพนั้นๆในมือถือ Android) 

ภาพรวมของการไหลของข้อมูลในแอพ :
Activity --> Screen --> ViewModel --> Database --> ViewModel --> Screen 

Link : https://github.com/git-aditep/TodoListJetpackCompose/tree/master/app/src/main/java/com/example/todolistjetpackcompose/roomDatabase

GitJub : ToDoList App Jetpack Compose

