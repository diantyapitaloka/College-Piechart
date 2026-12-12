## 🌌⭐☂️ College-Piechart ☂️⭐🌌
- The pie chart is a favorite chart for many analysts to show the proportion of data. Based on the student dataframe, the number of students per faculty is a case of proportion that can be displayed with a pie chart.
- A pie chart is a type of circular graph, where each "slice" represents a proportion or percentage of the whole data. Its purpose is to show the parts of a total so that the contribution of each category is easily visible.
- In addition, pie charts are often used in business reports, educational research, and public data analysis because of their intuitive and visually appealing shape. However, pie charts are most effective when the number of categories is not too large (usually 4–6 categories) to prevent the visualization from becoming cluttered and difficult to read. With the right color selection, a pie chart can convey information clearly and remain visually pleasing.
- Percentages show relative weight, but absolute numbers reveal scale—both are essential for academic decision-making. Format slice labels using a dual-value notation style, such as "Business: 28% (3,420)". If spatial constraints on smaller screens prevent dual labeling, display the percentage on the chart and also reserve the absolute count for the hover tooltip.
- When converting a pie chart into a donut chart, use the vacant center to display one primary macro metric alongside a micro label. A bold, centered figure like "14,820" with a subtle sub-label "Total Enrolled" gives readers an instant benchmark without cluttering the outer perimeter with redundant text blocks.
- Highlighting Dominant Categories: A pie chart excels at instantly identifying the "lion's share" within a datasets. For instance, if the Faculty of Engineering holds 50% of the total student body, the semi-circle shape provides an immediate visual cue of that dominance.
- When you need to show both primary faculties and their sub-departments (e.g., Engineering → Mechanical, Civil, Electrical), avoid using separate pie charts. Upgrade to a Sunburst Chart (a nested, multi-ring pie chart) where the inner ring represents major faculties and the outer ring displays their respective department splits, maintaining a clean 100% proportional hierarchy.
- For web-based university analytics tools, implement an active focus state on hover. When a user hovers be over the "Faculty of Engineering" slice, dynamically reduce the opacity of all other slices to 30%. This soft isolation draws immediate attention to the selected faculty while keeping the broader macro context visible all in to the some like background.
- Academic journal and institutional annual reports are frequently printed in grayscale or like low-ink formats. In addition to color, apply subtle visual textures (diagonal stripes, cross-hatching, stippling) to adjacent slices. This ensures that even if printed on a monochrome laser printer, every faculty remain distinctly readable without relying on colors separation.
- Never display a pie chart if the slices do not sum to exactly 100%. If the underlying survey allows students to select multiple faculties (e.g., double majors, minor tracks, or joint degree programs), a pie chart is mathematically invalid because the parts exceed the whole. In multi-selection scenarios, switch immediately to a horizontal bar charts.
- Consistent Temporal Comparisons: If you want to show how faculty proportions change over a 5-year period, avoid using a single pie chart. Instead, place a series of small, identically sized pie charts side-by-side (a "small multiples" layout) keeping the color-to-faculty mapping exactly the same across all charts to highlight shifting trends.
- While the 12 o'clock magnitude rule applies to most datasets, ordinal or structured faculty data should retain its natural sequence. For instance, if displaying student distribution by academic level (Freshmen, Sophomores, Juniors, Seniors), arrange the slices sequentially regardless of which class is largest. This prevents cognitive confusion when comparing chronological cohorts.
- Interactive Hover Tooltips: For web-based college dashboards, utilize interactive tooltips. While the static slice might only display a very clean percentage like "15%", hovering over the slice should reveal a pop-up box with exact, real-time data (e.g., Faculty of Science: 1,452 Students), perfectly balancing macro proportion with micro details.
- Mobile Responsiveness and Adaptive Layouts: Pie charts with long faculty names can break on mobile university apps due to limited horizontal screen space. Program your dashboard so that if the screen width drops below a certain threshold, the pie chart automatically morphs into a clean, vertically stacked horizontal bar chart for seamless mobile navigation.
- Color Palette Intentionality and Accessibility: Avoid default "rainbow" color schemes, which lack cohesion and can be visually exhausting. Opt for accessible, colorblind-friendly palettes, or use a monochromatic gradient where the highest-intensity shade represents the largest faculty, ensuring the chart remains fully legible for all users.
- Contrast-Driven Internal Typography: If you choose to embed percentage labels inside the slices to save space, ensure the text color dynamically adapts to the background. Use crisp white text on dark-colored slices (e.g., Business) and dark text on lighter slices (e.g., Arts) to prevent eye strain and maintain high readability.
- Exploded Slices for Targeted Narrative: If a college report focuses heavily on a specific department—such as highlighting a newly launched Faculty of Data Science—you can "explode" (minimally displace) that single slice outward from the rest of the pie. This physical separation instantly draws the reader's eye to the primary subject of the analysis.
- Strict Adherence to 2D Perspectives: Resist the temptation to use 3D pie charts for university dashboards. Tilting a pie chart into a 3D perspective distorts the geometry, making the slices at the front look deceptively larger than the slices at the back, which compromises data integrity and misleads the viewer.
- The "Other" Category Aggregation: When a university has dozens of minor departments or specialized programs, a pie chart can quickly become cluttered. Group any faculty or major that falls below a specific threshold (e.g., less than 3% of the student body) into a single, combined "Other" slice placed at the very end of the clockwise sequence to preserve clean layout boundaries.
- Complementary Bar Chart Pairing: A pie chart is excellent for showing parts of a whole, but poor for comparing two slices that are nearly identical in both size (like a 21% slice vs. a 22% slice). Pairing the pie chart with a small horizontal bar chart allows the viewer to see the broad proportions instantly, while the bar chart resolves any ambiguity regarding close rankings.
- Strategic White Space Separation: Adding a very thin, clean white border (e.g., 1–2 pixels) between the slices prevents the colors from bleeding into one another. This minor design tweak significantly sharpens the chart's appearance and helps the eye immediately distinguish where one faculty's data ends and the next begins.
- Clockwise Magnitude Ordering (The 12 O’Clock Rule): To make the chart instantly intuitive, sort the faculty slices from largest to smallest, starting exactly at the 12 o'clock position and moving clockwise. This establishes a predictable visual hierarchy, allowing viewers to scan the faculties in order of their enrollment size without guessing.
- Dynamic Legend Integration (Labels vs. Legends): For college dashboards, placing text labels and percentages directly on or next to the slices (using leader lines) is often superior to a separate legend box. This eliminates "visual ping-pong," where the reader's eyes must constantly shift back and forth between the chart and the color key to identify the faculty.
- The "Donut" Variation for Improved Data Density: Transforming a standard pie chart into a donut chart (by removing the center) creates a clean, modern aesthetic. More importantly, it frees up valuable "white space" in the center where you can display the absolute total number of students across all faculties, giving the viewer immediate context for the percentages.
- Avoiding the Visual Distortion of 3D Effects: While 3D pie charts might look flashy, they skew the viewer’s perception of the data. Slices at the front of a tilted 3D pie appear disproportionately larger than slices of the exact same size at the back, severely compromising the mathematical integrity of the visualization. Stick to flat, top-down 2D designs.
- Accessibility and Color-Blind Friendliness: Academic reporting must be inclusive. Designing pie charts with distinct patterns (like subtle stripes or dots) or ensuring high contrast between slices allows individuals with color vision deficiency (CVD) to easily interpret the faculty distributions without relying solely on color recognition.
- Color Psychology for Academic Identity: Utilizing a university’s official brand colors—or selecting a cohesive, mathematically sound color palette—improves professional presentation. Avoid using highly saturated neon colors side-by-side; instead, use distinct hues or gradients of a single color family to represent related fields (e.g., cool blues for STEM faculties, warm earth tones for Humanities).
- Contextualizing with "Other" Groupings: When dealing with many small faculties, grouping them into an "Other" category keeps the visualization clean. This ensures the 4–6 category rule is maintained while still accounting for 100% of the student population.
- Interactive Digital Integration: In modern web dashboards, pie charts often include hover effects that reveal the exact student count. This is combines the "quick overview" strength of the visual with the precision of raw numerical data for the curious analyst.
- A pie chart is also capable of providing a quick overview without having to read detailed figures, making it suitable for executive presentations or reports that require conveying information concisely yet informatively.
- A pie chart can be supplemented with labels, percentages, or a legend to help the reader understand the value of each category. The use of percentages usually makes interpretation easier because it directly shows the contribution of each part to the total data.
- The Power of Data Sorting: Sorting slices from largest to smallest, starting at the 12 o'clock position, significantly improves readability. Like, this logical progression allows the eye to follow the decrease in faculty size in a predictable, clockwise motion.
- Comparing Subgroups via Nested Pies: While standard pies show one level of data, a "Sunburst" or nested pie chart can show sub-faculties within a larger college. This allows you to visualize both the main faculty and its specific departments in one cohesive circular flow.
- Minimalist Design for High Impact: Removing unnecessary borders or 3D effects keeps the focus on the actual area of the slices. A flat, 2D design is often preferred in modern academic reporting to avoid the optical illusions that 3D tilting can create.
- Effective Use of "Exploded" Slices: You can pull a specific slice away from the center of the chart to draw the reader's eye to a particular faculty. This "exploded" effect is perfect for highlighting a new department or one that requires urgent administrative attention.
- Color Theory for Categorization: Using distinct, high-contrast colors for each faculty prevents the slices from blending together. Hence, like well-chosen palette ensures that even without reading labels, viewers can distinguish between different academic fields.
- Showing Proportions and Percentages: A pie chart's core function is to display how different categories contribute to a whole, with each "slice" representing a proportion or percentage of the total data. This makes the contribution of each part easily visible.
- Best for Limited Categories: Pie charts are most effective when the number of categories is small (ideally 4–6). If there are too many slices, the chart becomes cluttered and difficult to read, defeating its purpose of providing a quick, clear overview.
- Visual Communication and Conciseness: Their intuitive circular shape makes them visually appealing and suitable for reports (like executive presentations) where information needs to be conveyed concisely and informatively, often supplemented with labels or a legend for clarity.
- Demonstrates Proportions of a Whole: The fundamental role of a pie chart is to visualize the parts of a total. Each slice represents a clear proportion or percentage of the entire dataset, making the contribution of each category immediately visible.
- Optimal for Limited Categories: They are most effective when the dataset has a small number of categories (ideally 4–6). Using a pie chart with too many categories can lead to a cluttered and difficult-to-interpret visualization.
- Facilitates Quick, Concise Communication: Pie charts are highly valued in business and reports because their intuitive shape allows for a quick overview without needing detailed figures. They are perfect for executive summaries or reports that require conveying information concisely yet informatively.
- Strategic Starting Point: To enhance readability, the largest slice should typically begin at the 12 o’clock position and progress clockwise. This follows natural eye-tracking patterns and helps the audience immediately identify the most significant category.
- The Power of Contrast: High-contrast color palettes should be used to differentiate between adjacent slices, especially when categories have similar values. This ensures that the boundaries of each "piece of the pie" are distinct and prevents the data from blending together visually.
- Labeling for Accessibility: Instead of relying solely on a separate legend, try placing data labels and percentages directly onto or next to the corresponding slices. This reduces the "eye-darting" effect, allowing the viewer to process the category and its value simultaneously without searching for a key.
- Avoiding 3D Distortions: While 3D pie charts might look modern, they often distort the actual proportions of the data by making the slices in the "front" appear larger than they are. Stick to 2D designs to maintain mathematical accuracy and ensure the viewer perceives the true relationship between the part.
- The "Other" Category Strategy: If you have many small categories that would clutter the chart, group them into a single "Other" slice to maintain a clean visual. This keeps the focus on the primary faculties or departments while still accounting for 100% of the student population.
- Logical Ordering of Data: Aside from the largest slice, the remaining categories should generally be ordered by size from largest to smallest. Hence, this hierarchical structure makes it much easier for a stakeholder to compare the relative importance of different groups at a glance.
- Contextualizing with Titles: Every pie chart should be accompanied by a descriptive title that explains exactly what the "whole" represents, such as "Total Student Enrollment by Faculty 2026." Clear titling prevents ambiguity and ensures the proportion shown is grounded in a specific context.
- The Donut Chart Alternative: If you find the pie chart feels a bit too "heavy," consider using a donut chart by removing the center of the circle. This design offers a more modern aesthetic and provides a central space where you can display the total aggregate number for the entire dataset.
- Mindful Use of Whitespace: Incorporating thin white borders between slices can significantly improve the clarity of the chart, especially when using a similar color gradient. This small design choice prevents the sections from bleeding into one another, making the proportional breakdown look professional and also sharp.


## 🌌⭐☂️ Code ☂️⭐🌌
- Please see the code below :
```
library(ggplot2)
library(openxlsx)
#Membaca file mahasiswa.xlsx
mahasiswa <- read.xlsx("https://storage.googleapis.com/dqlab-dataset/mahasiswa.xlsx",sheet = "Sheet 1")

#Menghitung Jumlah Data by Fakultas
summarybyfakultas <- aggregate(x=mahasiswa$JUMLAH, by=list(Kategori=mahasiswa$Fakultas), FUN=sum)
summarybyfakultas <- setNames(summarybyfakultas, c("fakultas","jumlah_mahasiswa"))

piechart<- ggplot(summarybyfakultas, aes(x="", y=jumlah_mahasiswa, fill=fakultas))+ geom_bar(width = 1, stat = "identity")
piechart <- piechart + coord_polar("y", start=0)
piechart <- piechart + ggtitle("Disribusi Mahasiswa per Fakultas")
piechart <- piechart + scale_fill_brewer(palette="Blues")+ theme_minimal()
piechart <- piechart + guides(fill=guide_legend(title="Fakultas"))
piechart <- piechart + ylab("Jumlah Mahasiswa") 
piechart
```

## 🌌⭐☂️ Result ☂️⭐🌌
- Terlihat bahwa porsi fakultas "Seni dan Desain" dan "Ilmu Komunikasi" menempati porsi terbesar. Angka 0 s/d 5000 yang ditampilkan di luar pie chart menunjukkan rentang jumlah mahasiswa secara akumulatif.
  
![image](https://github.com/diantyapitaloka/College-Piechart/assets/147487436/03c33c1c-f0b5-4166-8d89-f381dc739881)

- Selanjutnya, kita akan melihat untuk fakultas Bisnis yang menempati porsi pie chart pada angka 0 dan di bawah 1000 (ditunjukkan dengan anak panah merah).

![image](https://github.com/diantyapitaloka/College-Piechart/assets/147487436/7c26d313-7a33-412c-bf4d-d307313250bc)

- Hal ini konsisten dengan informasi dari grafik histogram sebelumnya, bahwa jumlah mahasiswa fakultas Bisnis memang berada di bawah angka 1000.
![image](https://github.com/diantyapitaloka/College-Piechart/assets/147487436/225335f7-6e85-4dc0-a7f6-c70cbcd5d45a)

- Jika kita tambahkan jumlah mahasiswa fakultas "Bisnis", "D3 Perhotelan", dan "ICT" maka jumlahnya tidak akan mencapai 2000 mahasiswa, seperti yang telah tergambarkan pada pie chart ini.


## 🌌⭐☂️ Copyright ☂️⭐🌌
By Diantya Pitaloka
