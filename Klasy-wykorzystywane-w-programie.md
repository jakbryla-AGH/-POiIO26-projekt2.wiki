### Klasy wykorzystywane w programie
W programie wykorzystujemy kilka klas, które umożliwiają działanie naszej aplikacji

## TStation
Klasa TStation reprezentuje pojedynczą stację kolejową oraz tworzy globalną listę wszystkich takich stacji.
* **station_id**: Unikalny numer identyfikacyjny stacji (generowany automatycznie).
* **station_name**: Nazwa stacji (np. "Warszawa Centralna").

## TTrain
Klasa TTrain reprezentuje pojedynczy pociąg. Odpowiada ona za zarządzanie trasą pociągu, jego rozkładem jazdy oraz opóźnieniami.
* **name**: Nazwa pociągu (np. "Ślązak").
* **train_id**: Unikalny numer identyfikacyjny pociągu.
* **current_time**: Aktualny czas symulacji przypisany do pociągu.
* **furthest_station**: Indeks najdalszej stacji, do której pociąg dotarł.
* **faultyness**: Współczynnik awaryjności (prawdopodobieństwo zwiększenia opóźnienia).
* **station_list**: Wektor obiektów TStation, czyli kolejnych stacji.
* **departure_times**: Wektor z czasami odjazdów z poszczególnych stacji zapisane w minutach.
* **delay**: Aktualne opóźnienie pociągu

``
    void set_random_name();
    void build_station_list(int size, int start_time);
    void build_station_list(int size, int start_time,TStation start_station);
    void show_station_list();
    std::string get_station_list();

    // debug and value checking
    int get_id() {return this->train_id;};
    std::string get_id_przewoznik();
    void set_current_time(int time);
    std::string get_name() { return name; };

    //TStation get_name() {return this->name;};
    TStation get_curr_station();
    TStation get_next_station();
    TStation get_last_station(){return station_list[station_list.size()-1];};
    TStation get_index_station(int index) {return station_list[index];};


    std::string get_curr_station_disp(bool show_time);
    std::string get_next_station_disp(bool show_time);
    std::string get_last_station_disp(bool show_time);

    int get_curr_station_id();
    int get_next_station_id();
    int get_last_station_id();

    std::string time_to_string(int time);
    int get_time(){ return (departure_times[departure_times.size()-1] + delay); };

    // delay menagement
    void add_delay(int delaya_a);
    void reset_delay();

extern std::vector<std::string> TrainListNames;
extern std::vector<TTrain*> TrainExtern;
extern std::vector<std::string> Przewozniki;
``
