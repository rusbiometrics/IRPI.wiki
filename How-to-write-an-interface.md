Минимальным набором инструментов для создания совместимого с API интерфейса является C++ компилятор и текстовый редактор. При помощи этих инструментов Вам необходимо создать так называемый *shared object (\*.so)*, если испытания будут проводиться на UNIX-совместимых системах, или *dynamic linked library (\*.dll)* если это будет MS Windows. если вы не знаете какие инструменты Вам понадобятся, прочитайте [это](https://github.com/rusbiometrics/IRPI/wiki/How-to-prepare-testing-machine).

Давайте рассмотрим пример создания интерфейса, который наглядно объяснит что к чему.

Первое, с чего мы начнём, это наименование нашей библиотеки. Имя должно соответствовать следующему шаблону: **irpi_1N\_(name)\_(version)\_(cpu/gpu)**. Префикс **irpi** является обязательной частью и сообщает нам, что алгоритм участвует в испытаниях с IRPI-совместимым интерфейсом. Следующая обязательная часть **_1N_** говорит о том что алгоритм испытывается по схеме простой идентификации (один ко многим). Далее следует произвольная часть name, которую Вы придумываете самостоятельно (так, в примере, я буду использовать имя **null**, т.к. наш алгоритм будет простой болванкой не предназначенной для идентификации чего-либо). Далее, в наименовании библиотеки следует указать версию алгоритма. Заключительная часть наименования указывает устройство на котором будут производиться вычисления. Так **cpu** обозначает центральный процессор, **gpu** графический адаптер (видеокарту). Итак, в примере наш алгоритм будет называться **irpi_1N_null_0_cpu**. Таким образом, после сборки библиотеки мы должны будем получить файл irpi_1N_null_0_cpu.so. 

Мы готовы к созданию файлов исходного кода, которые будут собраны в нашу библиотеку *.so (или *.dll для MS Windows) файл. Создаём два файла: nullimplirpi1N.h и nullimplirpi1N.cpp (их имена не имеют особого значения и выбраны произвольно). Первый из них, с расширением *.h я использую для объявления класса **NullImplIRPI1N**:

```c++
#ifndef NULLIMPLIRPI1N_H_
#define NULLIMPLIRPI1N_H_

#include "irpi.h"

namespace IRPI {
    class NullImplIRPI1N : public IRPI::IdentInterface {
public:

    NullImplIRPI1N();
    ~NullImplIRPI1N() override;

    ReturnStatus
    initializeEnrollmentSession(const std::string &configDir) override;

    ReturnStatus
    createTemplate(
            const Image &img,
            TemplateRole role,
            std::vector<uint8_t> &templ) override;

    ReturnStatus
    finalizeEnrollment(
            const std::vector<std::pair<size_t,std::vector<uint8_t>>> &vtempl) override;

    ReturnStatus
    initializeIdentificationSession(
            const std::string &configDir) override;

    ReturnStatus
    identifyTemplate(const std::vector<uint8_t> &idTemplate,
            const size_t candidateListLength,
            std::vector<Candidate> &candidateList,
            bool &decision) override;

    static std::shared_ptr<IRPI::IdentInterface>
    getImplementation();

private:
    std::string configDir;
    std::string enrollDir;
    std::vector<size_t> labels;
    int counter;
    // Some other members
};
}

#endif /* NULLIMPLIRPI1N_H_ */
```    
Наличие такого класса, который будет выступать обёрткой нашего null-алгоритма идентификации, это основное требование API. Обратите внимание что, наш класс наследует от класса **IdentInterface** - базового абстрактного класса API. Объявление класса **IdentInterface** находится в заголовочном файле [irpi.h](https://github.com/rusbiometrics/IRPI/blob/master/irpi.h). Нам требуется определить реализацию всех объявленных здесь методов.

Определение методов класса вынесем в \*.cpp файл:

```c++
#include <cstring>
#include <cstdlib>

#include "nullimplirpi1N.h"

using namespace std;
using namespace IRPI;

NullImplIRPI1N::NullImplIRPI1N() {}

NullImplIRPI1N::~NullImplIRPI1N() {}

ReturnStatus
NullImplIRPI1N::initializeEnrollmentSession(const string &configDir)
{
    // Здесь мы должны переключить наш алгоритм в режим регистрации	
    // Необходимые для этого ресурсы можно загрузить с диска
    this->configDir = configDir;
    return ReturnStatus(ReturnCode::Success);
}

ReturnStatus
NullImplIRPI1N::createTemplate(const Image &img,
        TemplateRole role,
        vector<uint8_t> &templ)
{
    // Здесь мы должны обработать входные данные и создать биометрический шаблон	
    // Наш алгоритм-болванка будет генерировать одинаковый шаблон для любых входных данных
    string blurb{"Long time ago in a galaxy far far away..."};
    templ.resize(blurb.size());
    memcpy(templ.data(), blurb.c_str(), blurb.size());
    return ReturnStatus(ReturnCode::Success);
}

ReturnStatus
NullImplIRPI1N::finalizeEnrollment(
const std::vector<std::pair<size_t, std::vector<uint8_t>>> &vtempl)
{
    // Здесь мы должны запомнить все регистрационные шаблоны и, при необходимости,
    // провести с ними окончательные преобразования
    // Для алгоритма-болванки запомним только зарегистрированные метки     
    for(size_t i = 0; i < vtempl.size(); ++i)
        labels.push_back(vtempl[i].first);
    return ReturnCode::Success;
}

ReturnStatus
NullImplIRPI1N::initializeIdentificationSession(const string &configDir)
{
    // Здесь мы должны переключить наш алгоритм в режим идентификации	
    // Необходимые для этого ресурсы можно загрузить с диска
    this->configDir = configDir;
    return ReturnCode::Success;
}

ReturnStatus
NullImplIRPI1N::identifyTemplate(
        const vector<uint8_t> &idTemplate,
        const size_t candidateListLength,
        vector<Candidate> &candidateList,
        bool &decision)
{
    // Здесь алгоритм должен провести идентификацию
    // и записать её результаты в вектор кандидатов
    // Наш алгоритм-болванка всегда будет создавать
    // одинаковый вектор кандидатов
    for(size_t i = 0; i < candidateListLength; i++) {
        if(i < labels.size())
            candidateList.push_back(Candidate(true, labels[i], candidateListLength-i));
        else
            candidateList.push_back(Candidate(false, i, candidateListLength-i));
    }
    // Наш алгоритм-болванка также будет всегда сообщать,
    // что объект идентифицирован
    decision = true;
    return ReturnCode::Success;
}
 
shared_ptr<IdentInterface>
IdentInterface::getImplementation()
{
    // Возвращаем указатель на экземпляр класса NullImplIRPI1N
    return make_shared<NullImplIRPI1N>();
}
```  

Определение говорит само за себя. Позже, программа, которая будет выполнять тестирование библиотеки, создаст при помощи метода *getImplementation* и будет работать с экземпляром класса IdentifyInterface. Таким образом, мы подготовили исходники для сборки библиотеки (\*.so (или \*.dll) файла).

Далее будем исходить из того что работаем в ОС Linux Ubuntu. В этом случае, для сборки нашей библиотеки необходимо сделать следующее:

1) Загрузить исходники проекта IRPI:

```bash
git clone https://github.com/rusbiometrics/IRPI.git
```
2) Собрать нашу динамическую библиотеку (пусть исходники хранятся в директории nullImpl):

```bash
g++ -c -Wall -fPIC -DBUILD_SHARED_LIBRARY -InullImpl -IIRPI
-o nullimplirpi1N.o /nullImpl/nullimplirpi1N.cpp
g++ -shared -o irpi_1N_null_0_cpu.so nullimplirpi1N.o
```

3) Переместить \*.so файл в директорию /IRPI/API_bin/irpi_1N_null_0_cpu (путь определяется именем нашей библиотеки):

```bash
mkdir /IRPI/API_bin/irpi_1N_null_0_cpu
mv irpi_1N_null_0_cpu.so /IRPI/API_bin/irpi_1N_null_0_cpu 
``` 

Если вы знакомы с системой сборки qmake, то указанные выше шаги можно выполнить автоматически, предварительно подготовив соответствующий *.pro файл. Пример такого файла, вместе с файлами исходного кода которые мы описали выше, можно [найти здесь](https://github.com/rusbiometrics/IRPI/tree/master/nullImpl). В этом случае команды будут такими:

```bash
mkdir build
cd build
qmake ../nullImpl/nullimplirpi1N.pro
make
```

4) Добавить путь /IRPI/API_bin/irpi_1N_null_0_cpu в переменную среды LD_LIBRARY_PATH:

```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/IRPI/API_bin/irpi_1N_null_0_cpu
```

Вкратце, это всё что нужно для подготовки библиотеки к тестированию. Далее мы рассмотрим процесс запуска процедуры тестирования. [Перейти](https://github.com/rusbiometrics/IRPI/wiki/How-to-run-test).