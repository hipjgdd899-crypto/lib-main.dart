
import 'package:flutter/material.dart';

void main() {
  runApp(const GolpoGhorApp());
}

const cream = Color(0xFFFAF4E8);
const brown = Color(0xFF795548);
const darkBrown = Color(0xFF3E2723);

class GolpoGhorApp extends StatelessWidget {
  const GolpoGhorApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'GolpoGhor',
      theme: ThemeData(
        scaffoldBackgroundColor: cream,
        colorScheme: ColorScheme.fromSeed(
          seedColor: brown,
          surface: cream,
        ),
        useMaterial3: true,
      ),
      home: const HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  const HomePage({super.key});

  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {
  int selectedIndex = 0;
  String selectedCategory = 'All';
  String search = '';

  final categories = [
    'All', 'Romance', 'Thriller', 'Mystery', 'Short Stories'
  ];

  final books = [
    {'title': 'শেষের কবিতা', 'author': 'Rabindranath Tagore', 'lang': 'বাংলা'},
    {'title': 'পথের পাঁচালী', 'author': 'Bibhutibhushan', 'lang': 'বাংলা'},
    {'title': 'Pride and Prejudice', 'author': 'Jane Austen', 'lang': 'English'},
    {'title': 'The Secret Garden', 'author': 'Frances Hodgson', 'lang': 'English'},
  ];

  @override
  Widget build(BuildContext context) {
    final filteredBooks = books.where((book) {
      return book['title']!.toLowerCase().contains(search.toLowerCase()) ||
          book['author']!.toLowerCase().contains(search.toLowerCase());
    }).toList();

    return Scaffold(
      appBar: AppBar(
        backgroundColor: cream,
        title: const Text(
          'GolpoGhor',
          style: TextStyle(
            color: darkBrown,
            fontSize: 26,
            fontWeight: FontWeight.bold,
          ),
        ),
        actions: [
          IconButton(
            onPressed: () {},
            icon: const Icon(Icons.account_circle_outlined),
            color: brown,
          ),
        ],
      ),
      body: selectedIndex == 0
          ? SingleChildScrollView(
              padding: const EdgeInsets.all(18),
              child: Column(
                crossAxisAlignment: CrossAxisAlignment.start,
                children: [
                  const Text(
                    'Your World of Stories',
                    style: TextStyle(
                      fontSize: 25,
                      fontWeight: FontWeight.bold,
                      color: darkBrown,
                    ),
                  ),
                  const SizedBox(height: 6),
                  const Text(
                    'Discover stories. Explore imagination.',
                    style: TextStyle(color: brown),
                  ),
                  const SizedBox(height: 22),
                  TextField(
                    onChanged: (value) {
                      setState(() => search = value);
                    },
                    decoration: InputDecoration(
                      hintText: 'Search books or authors...',
                      prefixIcon: const Icon(Icons.search),
                      filled: true,
                      fillColor: Colors.white,
                      border: OutlineInputBorder(
                        borderRadius: BorderRadius.circular(16),
                        borderSide: BorderSide.none,
                      ),
                    ),
                  ),
                  const SizedBox(height: 25),
                  const Text(
                    'Explore Categories',
                    style: TextStyle(
                      fontSize: 19,
                      fontWeight: FontWeight.bold,
                      color: darkBrown,
                    ),
                  ),
                  const SizedBox(height: 12),
                  Wrap(
                    spacing: 8,
                    runSpacing: 8,
                    children: categories.map((category) {
                      final selected = selectedCategory == category;
                      return ChoiceChip(
                        label: Text(category),
                        selected: selected,
                        selectedColor: brown,
                        labelStyle: TextStyle(
                          color: selected ? Colors.white : darkBrown,
                        ),
                        onSelected: (_) {
                          setState(() => selectedCategory = category);
                        },
                      );
                    }).toList(),
                  ),
                  const SizedBox(height: 28),
                  const Text(
                    'Popular Books',
                    style: TextStyle(
                      fontSize: 20,
                      fontWeight: FontWeight.bold,
                      color: darkBrown,
                    ),
                  ),
                  const SizedBox(height: 14),
                  ...filteredBooks.map((book) => Card(
                        color: Colors.white,
                        margin: const EdgeInsets.only(bottom: 12),
                        child: ListTile(
                          leading: Container(
                            width: 48,
                            height: 58,
                            decoration: BoxDecoration(
                              color: const Color(0xFFE8D8C3),
                              borderRadius: BorderRadius.circular(8),
                            ),
                            child: const Icon(
                              Icons.menu_book,
                              color: brown,
                              size: 28,
                            ),
                          ),
                          title: Text(
                            book['title']!,
                            style: const TextStyle(
                              color: darkBrown,
                              fontWeight: FontWeight.bold,
                            ),
                          ),
                          subtitle: Text(
                            '${book['author']} • ${book['lang']}',
                          ),
                          trailing: const Icon(
                            Icons.arrow_forward_ios,
                            size: 16,
                            color: brown,
                          ),
                          onTap: () {
                            ScaffoldMessenger.of(context).showSnackBar(
                              const SnackBar(
                                content: Text('Book will be available soon!'),
                              ),
                            );
                          },
                        ),
                      )),
                ],
              ),
            )
          : Center(
              child: Text(
                selectedIndex == 1 ? 'My Library' : 'My Profile',
                style: const TextStyle(
                  fontSize: 24,
                  color: darkBrown,
                ),
              ),
            ),
      bottomNavigationBar: NavigationBar(
        backgroundColor: Colors.white,
        selectedIndex: selectedIndex,
        onDestinationSelected: (index) {
          setState(() => selectedIndex = index);
        },
        destinations: const [
          NavigationDestination(
            icon: Icon(Icons.home_outlined),
            selectedIcon: Icon(Icons.home),
            label: 'Home',
          ),
          NavigationDestination(
            icon: Icon(Icons.bookmark_outline),
            label: 'Library',
          ),
          NavigationDestination(
            icon: Icon(Icons.person_outline),
            label: 'Profile',
          ),
        ],
      ),
    );
  }
}
# lib-main.dart
