Imagine you’re explaining this function to another student who hasn’t seen the code. 
Answer in your own words: 
1. What is the purpose of calculateTaskScore? 
What does the returned int represent? 
2. What factors affect the score? 
List everything you think influences the final score (even if you’re unsure). 
3. Which factors increase the score, and which decrease it? 
(You don’t need exact numbers yet — just directionally.) 
4. If two tasks are compared, what kind of task would get a higher score? 
Describe a “high-score” task vs a “low-score” task. 
1. The Goal 
• Purpose: To determine how much attention a task needs. 
• The int: A Priority Score. Higher = more urgent. 
2. The Factors 
• Priority Level: (Low to Urgent). 
• Due Date: (Overdue, today, or upcoming). 
• Status: (In progress, in review, or finished). 
• Tags: (Keywords like "blocker" or "critical"). 
• Update Recency: (If it was modified today). 
3. Score Direction 
• Increases Score (+): High priority levels, deadlines that are close or past due, 
"blocker" tags, and recent updates. 
• Decreases Score (-): Completing the task or moving it into the review stage. 
In short: 
• High Score: An overdue, urgent task that is currently a "blocker." 
• Low Score: A completed task with a low priority and no deadline. 
@Test 
@DisplayName("URGENT task due today with blocker tag and recent update should 
produce exact score") 
void urgentTaskDueTodayProducesExpectedScore() { 
// Given: a fixed point in time to avoid flakiness 
LocalDateTime fixedNow = LocalDateTime.of(2026, 2, 9, 10, 0); 
// And: a task that triggers specific scoring rules only 
Task task = Task.builder() 
.priority(TaskPriority.URGENT)
.dueDate(fixedNow.plusHours(1))
.status(TaskStatus.IN_PROGRESS)              
.tags(List.of("blocker"))       
              //
 +40 
             //
             //
 +8 
.updatedAt(fixedNow.minusMinutes(10))
.build(); 
 still "due today" → +20 
// no penalty 
        //
 updated < 1 day → +5 
// When: calculating the score at the same fixed time 
int score = TaskUtils.calculateTaskScore(task); 
// Then: the score is exactly the sum of the intended rules 
int expectedScore = 40   // priority 
+ 20   // due today 
+ 8    // blocker tag 
+ 5;   // recent update 
assertEquals( 
expectedScore, 
score, 
        "URGENT task due today with blocker tag and recent update should have exact 
expected score" 
    ); 
} 
 
 
a test that demonstrates the bug 
 
@Test 
@DisplayName("Task updated less than 24 hours ago should receive recent update bonus") 
void taskUpdatedLessThan24HoursAgoGetsBonus() { 
    // Given: a fixed reference time 
    LocalDateTime now = LocalDateTime.of(2026, 2, 9, 12, 0); 
 
    Task task = Task.builder() 
        .priority(TaskPriority.LOW)                 // neutral base 
        .status(TaskStatus.IN_PROGRESS)             // no penalty 
        .updatedAt(now.minusHours(23))              // less than 24h ago 
        .tags(List.of())                            // no tag bonus 
        .build(); 
 
    // When 
    int score = TaskUtils.calculateTaskScore(task); 
 
    // Then 
    assertEquals( 
        10 + 5, // LOW priority (10) + recent update bonus (5) 
        score, 
        "Task updated less than 24 hours ago should receive +5 recent update bonus" 
    ); 
} 
 
fixed the code to make the test pass. 
 
    /** 
     * Calculate a priority score for a task based on multiple factors. 
     */ 
    public static int calculateTaskScore(Task task) { 
        // Base priority weights 
        Map<TaskPriority, Integer> priorityWeights = Map.of( 
            TaskPriority.LOW, 
            1, 
            TaskPriority.MEDIUM, 
            2, 
            TaskPriority.HIGH, 
            3, 
            TaskPriority.URGENT, 
            4 
        ); 
 
        // Calculate base score from priority 
        int score = priorityWeights.getOrDefault(task.getPriority(), 0) * 10; 
 
        // Add due date factor (higher score for tasks due sooner) 
        if (task.getDueDate() != null) { 
            long daysUntilDue = ChronoUnit.DAYS.between( 
                LocalDateTime.now(), 
                task.getDueDate() 
            ); 
 
            if (daysUntilDue < 0) { // Overdue tasks 
                score += 30; 
            } else if (daysUntilDue == 0) { // Due today 
                score += 20; 
            } else if (daysUntilDue <= 2) { // Due in next 2 days 
                score += 15; 
            } else if (daysUntilDue <= 7) { // Due in next week 
                score += 10; 
            } 
        } 
 
        // Reduce score for tasks that are completed or in review 
        if (task.getStatus() == TaskStatus.DONE) { 
            score -= 50; 
        } else if (task.getStatus() == TaskStatus.REVIEW) { 
            score -= 15; 
        } 
 
        // Boost score for tasks with certain tags 
        if ( 
            task 
                .getTags() 
                .stream() 
                .anyMatch(tag -> 
                    List.of("blocker", "critical", "urgent").contains(tag) 
                ) 
        ) { 
            score += 8; 
        } 
 
        // Boost score for recently updated tasks 
long hoursSinceUpdate = ChronoUnit.HOURS.between( 
    task.getUpdatedAt(), 
    LocalDateTime.now() 
); 
if (hoursSinceUpdate < 24) { 
    score += 5; 
} 
        return score; 
    } 
 
 
PART4 
import static org.junit.jupiter.api.Assertions.*; 
import org.junit.jupiter.api.Test; 
 
import java.time.LocalDateTime; 
import java.util.List; 
 
class TaskPriorityManagerIT { 
 
    @Test 
    void returnsHighestPriorityTasksInCorrectOrder() { 
        LocalDateTime now = LocalDateTime.now(); 
 
        Task lowOverdue = new Task( 
            "low overdue", 
            TaskPriority.LOW, 
            TaskStatus.TODO, 
            now.minusDays(1), 
            List.of(), 
            now.minusDays(2) 
        ); 
 
        Task urgent = new Task( 
            "urgent", 
            TaskPriority.URGENT, 
            TaskStatus.TODO, 
            now.plusDays(5), 
            List.of("critical"), 
            now 
        ); 
 
        Task doneHigh = new Task( 
            "done high", 
            TaskPriority.HIGH, 
            TaskStatus.DONE, 
            now.plusDays(1), 
            List.of(), 
            now 
        ); 
 
        List<Task> top = 
            TaskPriorityManager.getTopPriorityTasks( 
                List.of(lowOverdue, urgent, doneHigh), 
                2 
            ); 
 
        assertEquals(List.of(urgent, lowOverdue), top); 
    } 
} 
 

  
  
 
